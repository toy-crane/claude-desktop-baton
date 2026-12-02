# Claude Code Projects

## Decisions

- A switch does not copy, recreate, or link Claude Code Projects (the
  coordinator conversation and its setup) or their threads to the target
  account. Each account keeps only the projects created under it.

## Boundaries

- This covers what Claude keeps on its servers for a project: the coordinator
  conversation, goal, instructions, memory files, context and environment
  settings, and cloud threads.
- A local thread is a Remote Control session on this Mac. Session sync already
  decides how those are handled at a switch (`session-sync.md`); this decision
  does not change that.
- The Code tab's new-session presets (`ccd-session-presets.json`, kept per
  account on this Mac) are a different feature. This decision does not settle
  whether they are copied.

## Why

Projects and their threads live on claude.ai under the account that created
them, not in files on this Mac, so the switch-time file copy that moves Code
sessions cannot reach them. Claude's documentation rules out moving them: a
project belongs to one user and cannot be shared, a thread cannot be moved or
copied out of its project, and data exports do not include the new projects.
The only way to copy one would be to call claude.ai's private endpoints as both
accounts, which can break with any Claude update and works around a limit
Claude sets on purpose.

## Reconsider when

- Claude offers a supported way to share, transfer, copy, export, or import a
  project or its threads between accounts or organizations.
- Claude starts storing a project's setup or threads in files on the Mac.

## Still-rejected alternatives

- Recreating a project under the target account through claude.ai's private
  endpoints (copying its instructions, memory, and settings) — undocumented,
  fragile, and against the documented one-owner rule; revisit only if a
  supported API appears.

## Evidence worth preserving

- On 2026-12-02, Claude Code's Projects documentation
  (https://code.claude.com/docs/en/claude-projects) said a project belongs to
  one user and can't be shared, and a thread can't be moved or copied to
  another project or out on its own. Claude's help article on the new projects
  said data exports don't include them yet. Projects were in public beta on
  Pro, Max, Ultra, Team, and Enterprise.
- The same day, Claude Desktop 7.37095.0 kept no project or thread store under
  `~/Library/Application Support/Claude`; Code session records held no project
  or thread field.

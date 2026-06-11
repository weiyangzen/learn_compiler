# Research: sources/llvm-project/clang/test/Modules/symlink-to-modular-header.c

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/symlink-to-modular-header.c`
- Purpose: tests warnings for including a symlink that resolves to a modular header when the symlink path itself is not covered by a module map.
- Important symbols/configuration: uses `split-file`, creates `covered` and `uncovered` symlinks, enables `-Wmmap-deprecated-symlink-to-modular-header`, and also tests `-fmodules-lazy-load-module-maps` plus PCM-backed loading.
- Dependencies/integration: synthesizes `ModuleA`, `ModuleB`, `SymlinkA`, and a separate `pthread` extern-module scenario entirely inside the test body.
- Risks/study notes: this exercises filesystem identity versus module ownership, including the tricky path where a module is loaded from PCM before the symlinked include is seen.

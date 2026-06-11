# Research: sources/llvm-project/clang/test/Driver/linker-wrapper-canonical-prefixes.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linker-wrapper-canonical-prefixes.c`
Purpose: ensures `clang-linker-wrapper` resolves sibling `clang` via the symlinked executable path and forwards `--no-canonical-prefixes` to sub-invocations. Dependencies include synthetic executables, offload object packaging, and dry-run output; integration role is wrapper self-location and tool re-entry behavior. Risk: path-resolution behavior is platform-sensitive and string-checked.

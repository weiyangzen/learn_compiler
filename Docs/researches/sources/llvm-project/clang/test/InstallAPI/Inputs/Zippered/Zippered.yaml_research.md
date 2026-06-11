# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.yaml

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Zippered/Zippered.yaml`
Purpose: generated Mach-O fixture for the zippered framework, derived from the commented compilation recipe. Important content: dual `LC_BUILD_VERSION` entries for macOS and Mac Catalyst, exported functions/objects (`_a`, `_image`, API functions), and no binds beyond system libs, reflecting a very small binary surface. Dependencies/integration: binary counterpart to `Zippered.h` and `Zippered_Private.h`, used to validate InstallAPI behavior against a target-variant dylib. Risks/study: symbol list is intentionally sparse, so any accidental export addition or platform-load-command drift changes the test meaning.

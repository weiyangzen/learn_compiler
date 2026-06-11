# Research: sources/llvm-project/clang/test/Driver/ps5-sdk-root.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/ps5-sdk-root.c`
- Purpose: tests PS5 SDK root discovery and warnings for missing `target/include` and `target/lib`.
- Important configuration: warning expectations for `SCE_PROSPERO_SDK_DIR`, `--sysroot`, `-isysroot`, `-nostdinc`, `-nostdlibinc`, and ThinLTO suppression via `-fthinlto-index=`.
- Dependencies: response file `%t.rsp`, environment variable setup, temporary directory trees, `FileCheck`.
- Integration role: defines when the driver should treat SDK layout problems as diagnosable and when user-supplied search-path control suppresses checks.
- Risks: path-existence semantics are platform-sensitive; warning text is part of the contract and can make refactors noisy.
- Study note: the `ISYSTEM` check shows header search and library search are intentionally decoupled.

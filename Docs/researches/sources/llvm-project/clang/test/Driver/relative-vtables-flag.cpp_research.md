# Research: sources/llvm-project/clang/test/Driver/relative-vtables-flag.cpp

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/relative-vtables-flag.cpp`
- Purpose: tests target-gated forwarding of `-fexperimental-relative-c++-abi-vtables`.
- Important configuration: enabled only for `aarch64-unknown-fuchsia`; explicitly disabled or absent for Fuchsia with `-fno-...` and for Linux.
- Dependencies: `FileCheck` on `-###` output.
- Integration role: protects ABI-affecting feature gating by target and explicit opt-out.
- Risks: target-default policy changes would require test updates across both allow and deny paths.
- Study note: the file checks only driver flag propagation, not generated ABI artifacts.

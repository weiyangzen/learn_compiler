# Research: sources/llvm-project/clang/test/Driver/fsanitize-minimal-runtime.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-minimal-runtime.c`
Large compatibility test for `-fsanitize-minimal-runtime` across UBSan, integer/implicit-conversion subsets, MemTag, CFI, scudo, safe-stack, shadow-call-stack, and invalid pairings with ASan/HWASan/TSan/vptr. Important behavior includes forcing CFI trap mode under minimal runtime and selectively forwarding `-fsanitize-handler-preserve-all-regs`; this is central to sanitizer runtime ABI policy.

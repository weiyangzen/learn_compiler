# Research: sources/llvm-project/clang/test/Headers/xmmintrin-unsupported.c

Source group: `group-005827-680b3f1c2f4b`
Grouped report: `Docs/researches/groups/group-005827-680b3f1c2f4b_research.md`

## `sources/llvm-project/clang/test/Headers/xmmintrin-unsupported.c`
Purpose: negative test that `<xmmintrin.h>` rejects unsupported architectures. Important config: compiles for `aarch64`, expects failure text “only meant to be used on x86 and x64 architecture”, requires x86 registered target for header availability in the test suite. Integration role: validates target gating diagnostics. Risk/study note: message text is part of the contract here, so diagnostics wording changes can break it.

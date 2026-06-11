# Research: sources/llvm-project/clang/lib/Headers/llvm_libc_wrappers/string.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/llvm_libc_wrappers/string.h`
Offload-only wrapper for `string.h`, enabled for OpenMP/HIP/CUDA/SPIR-V. Like `ctype.h`, it includes the next header and sets up a device attribute macro without redeclaring anything yet. The visible dependency is target macro detection plus system `string.h`; the integration role is header interception for future device-specialized declarations. Risk is incomplete coverage and target skew, especially because SPIR-V is allowed here but not in several sibling wrappers.

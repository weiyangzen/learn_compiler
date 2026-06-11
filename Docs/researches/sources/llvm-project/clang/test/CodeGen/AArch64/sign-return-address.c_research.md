# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sign-return-address.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sign-return-address.c`
- Purpose: tests Clang’s lowering of return-address signing and branch-protection driver flags into function and module LLVM attributes.
- Important symbols/config: `-msign-return-address={none,all,non-leaf}` and `-mbranch-protection={none,pac-ret+leaf,pac-ret+b-key,bti}`; single function `foo()` is the probe point.
- Dependencies/integration: target is `aarch64-none-elf`; `FileCheck` inspects both per-function attributes like `"sign-return-address-key"` and module flags such as `!"sign-return-address-all"`.
- Risks/study notes: coverage is intentionally minimal but ABI/toolchain-relevant; the main thing to study is the split between function attributes and module metadata, plus the distinction between A-key, B-key, leaf/all, and BTI-only modes.

# Research: sources/llvm-project/clang/test/CodeGen/cf-runtime-abi.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cf-runtime-abi.c`
- Purpose: verifies how `__builtin___CFStringMakeConstantString` is lowered under different `-fcf-runtime-abi` settings and targets.
- Important symbols/configuration: covers default/`objc`/`standalone` plus `swift`, `swift-5.0`, `swift-4.2`, `swift-4.1`; checks the emitted `_unnamed_cfstring_` initializer and the referenced runtime class symbols.
- Dependencies/integration: ties Clang frontend option parsing to ABI-specific layout of `%struct.__NSConstantString_tag`, including pointer-width-sensitive fields and platform-specific Swift mangled names (`SwiftFoundation` vs `Foundation`).
- Risks/study notes: the test is ABI-fragile by design; the main things to compare are class reference symbol spelling, the second header field (`1` vs `5`), and 32-bit vs 64-bit length field sizing/alignment.

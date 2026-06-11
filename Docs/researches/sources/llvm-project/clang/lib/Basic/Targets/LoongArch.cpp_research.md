# Research: sources/llvm-project/clang/lib/Basic/Targets/LoongArch.cpp

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/LoongArch.cpp`
Implements most LoongArch frontend target behavior: GCC register tables, asm constraint parsing/conversion, predefined macros, builtin registration, feature-map initialization, and `target("...")` attribute parsing. Important symbols are `getGCCRegNames`/`getGCCRegAliases`, `getTargetDefines`, `handleTargetFeatures`, `parseTargetAttr`, and the builtin shard tables built from `BuiltinsLoongArch*.def`; it depends on `MacroBuilder`, `TargetBuiltins`, and `llvm::LoongArch` parser helpers. Integration-wise this is the source of Clang-visible LoongArch ABI/ISA semantics; risks are manual feature synchronization across `handleTargetFeatures`/`hasFeature`/macro emission, brittle composite `__loongarch_arch` logic for `la64v1.1`, and hand-parsed multi-char constraints (`ZB`/`ZC`).

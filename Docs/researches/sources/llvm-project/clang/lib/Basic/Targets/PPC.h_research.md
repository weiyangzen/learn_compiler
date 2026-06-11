# Research: sources/llvm-project/clang/lib/Basic/Targets/PPC.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/PPC.h`
Declares the PPC target hierarchy, arch-definition bitmask system, CPU-to-`ArchDefs` mapping in `setCPU`, feature flags, asm constraints, mangling policy, and 32/64-bit/AIX subclasses. Important configuration points are `ABI`, `FloatABI`, `HasAltivec`/`HasVSX`/`HasMMA`/`HasQuadwordAtomics`, the ABI-specific constructors, and `setFeatureEnabled`’s cascading feature implications. Integration note: much PPC behavior is encoded directly in this header rather than delegated to parser tables; study risk is the amount of cross-field coupling between CPU selection, ABI, features, and emitted macros.

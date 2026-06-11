# Research: sources/llvm-project/llvm/include/llvm/ProfileData/ItaniumManglingCanonicalizer.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/ItaniumManglingCanonicalizer.h`
- Purpose: declares a canonicalizer that groups equivalent Itanium mangling fragments so differently-built binaries can still match symbol-based data such as profiles.
- Important symbols: `EquivalenceError` reports invalid or too-late equivalence insertion; `FragmentKind` distinguishes name/type/encoding fragments; `addEquivalence`, `canonicalize`, and `lookup` are the public API; canonical keys are opaque `uintptr_t`.
- Dependencies/config: minimal surface, only `StringRef` and ABI export; implementation is hidden behind `Impl`.
- Integration role: likely used by remapping/profile-lookup layers that need stable cross-toolchain name equivalence without rewriting all mangled names.
- Risks: lifetimes of passed mangling strings must outlive the canonicalizer; `ManglingAlreadyUsed` means equivalences are order-sensitive once canonicalization has begun.
- Study notes: this header is contract-heavy and implementation-light; the most important practical detail is that canonicalization can fail with `Key()` on invalid manglings.

# Research: sources/llvm-project/clang/include/clang/Sema/RISCVIntrinsicManager.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/RISCVIntrinsicManager.h`
Purpose: abstract interface for Sema support that lazily creates RISC-V intrinsic declarations during lookup.

- Important symbols: `sema::RISCVIntrinsicManager`, `IntrinsicKind`, `InitIntrinsicList()`, and `CreateIntrinsicIfFound(...)`.
- Configuration/encoding details: the supported categories are enumerated as `RVV`, `SIFIVE_VECTOR`, and `ANDES_VECTOR`; the interface is intentionally minimal and purely virtual.
- Dependencies: `LookupResult`, `IdentifierInfo`, and `Preprocessor`.
- Integration role: allows target-specific intrinsic managers to hook identifier lookup, populate symbol tables, and expose vector intrinsic APIs without baking concrete target logic into generic Sema declarations.
- Risks: interface does not expose ownership/lifetime or threading guarantees; concrete implementations must ensure lookup-time creation is deterministic and consistent with preprocessor/target state.
- Study notes: this file is just the contract. Real behavior lives in implementation classes elsewhere.

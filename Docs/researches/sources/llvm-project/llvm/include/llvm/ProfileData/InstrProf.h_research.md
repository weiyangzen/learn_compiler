# Research: sources/llvm-project/llvm/include/llvm/ProfileData/InstrProf.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProf.h`

- Purpose: the main instrumentation-profile umbrella header defining naming conventions, file formats, error types, symbol-table machinery, records, and utilities for PGO/coverage/value profiling.
- Important symbols/config:
  - Stream/patching: `ProfOStream`, `PatchItem`.
  - Naming/section helpers: `getInstrProfSectionName`, many `getInstrProf*VarPrefix/Name` functions, coverage-variable names, runtime hook names.
  - PGO naming/canonicalization: `getPGOFuncName`, `getIRPGOFuncName`, `getPGOFuncNameVarName`, metadata helpers.
  - Error model: `instrprof_error`, `InstrProfError`.
  - Symbol table: `InstrProfSymtab` for MD5/name/address/vtable resolution.
  - Records: `InstrProfValueSiteRecord`, `InstrProfRecord`, `NamedInstrProfRecord`.
  - Format namespaces: `IndexedInstrProf` and `RawInstrProf`, each with versioning, magic, and layout structs (`Header`, `Summary`, `ProfileData`, `VTableProfileData`).
  - Profiling kind flags: `InstrProfKind`.
- Dependencies: this header spans IR, profile summary, triples/host, endian streams, MD5, command-line flags, and large generated schemas from `InstrProfData.inc`.
- Integration role: central contract between instrumented code generation, compiler-rt runtime emission, profile readers/writers, PGO optimization passes, and coverage subsystems.
- Risks:
  - Many APIs are format-version sensitive; both indexed and raw formats evolve independently.
  - Name handling mixes raw names, IRPGO names, canonical names, MD5 hashes, and address mappings; incorrect choice leads to missed profile matches.
  - `InstrProfSymtab` uses sorted mutable vectors finalized lazily; callers depend on that hidden invariant.
  - `InstrProfRecord` merges/scales both counter and value-profile data, so partial updates can desynchronize counts and value sites if misused.
- Study notes:
  - `InstrProfData.inc` is the schema source for multiple on-disk/in-memory structs.
  - Conceptually split the file into four layers: naming/runtime hooks, symbol/name resolution, logical profile records, and raw/indexed binary format definitions.

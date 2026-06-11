# Research: sources/llvm-project/clang/test/OpenMP/target_data_codegen.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_codegen.cpp`
- Purpose: broad IR codegen suite for `target data` mapping semantics, split into many `CK*` subtests selected by preprocessor macros.
- Important symbols/config:
  - `CK1`: core `target data` begin/end mapper calls for globals, locals, VLAs, explicit devices, conditional mapping, `always`, pointer attachment (`gb.b[:3]`), `close`, `always close`.
  - `CK1A`: `present` and `always close present` map-type bit encodings.
  - `CK2`/`CK4`: member-pointer slice mapping from class methods, including attach entries and conditional/device gating.
  - `CK3`: verifies no target-data runtime calls when no `-fopenmp-targets` was provided.
  - `CK5`/`CK6`: `close` modifier on scalars and deeply nested struct-pointer member accesses.
  - `CK7`: `use_device_ptr` and `use_device_addr` constant sizes/maptypes.
  - `CK8`/`CK9`: `present` propagation through structured mappings and scalar `tofrom`.
  - Shared `ST<T>`, `STT<T>`, globals `gb`, `gc`, nested `S1/S2` provide structured map operands.
- Dependencies: OpenMP runtime entrypoints `__tgt_target_data_begin_mapper`/`end_mapper`, map-type bitmask encoding, pointer-attach/member-of semantics, target-triple width differences.
- Integration role: large regression harness for OpenMP target-data lowering details and offload-map ABI constants.
- Risks: dense and brittle; many checks rely on exact bit flags, ordering of generated arrays, and specific pointer arithmetic patterns.
- Study notes: treat each `CK*` block as an independent focused test rather than one coherent program.

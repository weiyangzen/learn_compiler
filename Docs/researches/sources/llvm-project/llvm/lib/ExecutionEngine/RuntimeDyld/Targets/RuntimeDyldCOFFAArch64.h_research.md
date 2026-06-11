# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFAArch64.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFAArch64.h`
- Purpose: COFF/AArch64 relocation parser and resolver, including synthetic long-branch stubs and COFF-specific unwind-section bookkeeping.
- Important symbols/configuration: helper encoders `add16`, `or32le`, `write32AArch64Imm`, `write32AArch64Ldr`, `write32AArch64Addr`; `INTERNAL_REL_ARM64_LONG_BRANCH26`; `generateRelocationStub`; `getImageBase`.
- Dependencies: `RuntimeDyldCOFF`, COFF relocation constants, COFF object/symbol APIs, endian helpers.
- Integration role: converts COFF relocations into `RelocationEntry` records, synthesizes stubs for out-of-range/external `BRANCH26`, and resolves instruction encodings during final relocation application.
- Risks: instruction-bitfield encoding is hand-written and range-sensitive. `ADDR32NB` and image-base computations assume a coherent section layout; branch/stub logic is easy to break if addend decoding changes.
- Study notes: the flow is parse raw encoded immediate from object bytes, optionally redirect through `generateRelocationStub`, then resolve with arch-specific encoders. The internal relocation type exists only to patch the generated stub body.

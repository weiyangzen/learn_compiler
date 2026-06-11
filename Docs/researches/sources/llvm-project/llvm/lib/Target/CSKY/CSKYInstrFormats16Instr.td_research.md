# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormats16Instr.td

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormats16Instr.td`
- Purpose: defines the 16-bit instruction-format families used by compact/non-E2 encodings.
- Important symbols/configuration: core classes include `J16`, `J16_B`, `R16_*` arithmetic/compare/jump forms, immediate forms like `I16_Z_8`, `I16_SP_IMM7`, `I16_XZ_IMM5`, load/store forms `I16_XZ_LDST` and `I16_ZSP_LDST`, and Java-specific `I16_BPushPop`.
- Integration, risks, study notes: register classes (`mGPR`, `sGPR`, `GPRSP`) and tiny immediate/offset fields are critical constraints that surface later in frame lowering, immediate materialization, and branch reach; when studying compressed codegen behavior, this file is the first stop.

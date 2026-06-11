# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo16Instr.td

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo16Instr.td`
- Purpose: defines 16-bit CSKY ISA instructions, 16-bit specific branches and constant-pool loads, and compression mappings from 32-bit instructions.
- Important symbols/configuration: adds `CSKY_NIE` and `CSKY_NIR` SDNodes, 16-bit symbol operands `br_symbol_16bit` and `constpool_symbol_16bit`, many `R16_*`/`I16_*` instructions, and `CompressPat` rules mapping 32-bit opcodes to 16-bit encodings.
- Dependencies: includes `CSKYInstrFormats16Instr.td`; reuses operand classes and pattern multiclasses defined in `CSKYInstrInfo.td`, so it is not standalone.
- Integration role: provides the short-encoding half of the backend. The compression table is especially important because it teaches TableGen how post-isel compression can replace 32-bit ops with 16-bit equivalents when register/immediate constraints match.
- Risks: many instructions are limited to `sGPR` or `mGPR`; register-class mismatch is the main hidden constraint. Constant materialization is marked as a temporary workaround for `e801`, so it is likely fragile or suboptimal.
- Study notes: read the compression section after the real opcode definitions; it makes the architectural split between 32-bit semantic ops and 16-bit encodings much clearer.

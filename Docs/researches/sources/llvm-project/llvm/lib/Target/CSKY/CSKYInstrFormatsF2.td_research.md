# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormatsF2.td

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormatsF2.td`
- Purpose: TableGen format library for FPUv3 (“Float2.0”) instructions.
- Important symbols/configuration: `CSKYInstF2` sets `HasFPUv3_SF` and decoder namespace `FPUV3`; the file defines `F2_XYZ` ALU forms, rounding-mode families `F2_XZ_RM`, compare forms, immediate/register addressing load-store formats, load/store-multiple encodings, conditional FP ops, and `F2_LRW`.
- Integration, risks, study notes: unlike F1, this encoding uses 5-bit FP registers and a distinct decoder namespace, so it maps to different register classes and spill opcodes in C++; compare this file directly with F1 to understand v2/v3 backend divergence.

# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXsf.td

Source group: `group-006212-abe69b139d5b`
Grouped report: `Docs/researches/groups/group-006212-abe69b139d5b_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsRISCVXsf.td`
- Purpose: SiFive vendor-extension intrinsic file, mostly for custom vector/custom coprocessor style encodings plus tile/matrix operations.
- Important symbols/configuration: several generic custom-instruction classes encode opcode fields as immediates (`RISCVSFCustomVC_X`, `...XV`, `...XVV`, `...XVW`) with optional side effects and optional immediate scalar operands; additional helpers cover custom vector MAC (`RISCVSFCustomVMACC`), FP narrowing clip (`RISCVSFCustomVFNRCLIP*`), tile set/load/store, and matrix multiply (`RISCVSFCustomMatMul`).
- Dependencies: heavily reuses `RISCVVIntrinsic` and other RVV-style conventions from the main RISC-V file; uses TableGen `foreach` loops to generate many type-suffixed variants.
- Integration role: exposes a wide vendor surface while preserving enough structure for backend lowering: immediate opcode fields, VL location, scalar operand index, and side-effect classification are all encoded in the class templates.
- Risks: this file is dense with positional semantics. The custom classes overload operands with encoded bitfields (`bit<27-26>`, `bit<24-20>`, `bit<11-7>`, `sew`, `log2lmul>`), so argument ordering mistakes would be easy and serious. Several tile/matrix ops are marked side-effecting even when `IntrNoMem`, reflecting architectural state outside normal memory.
- Study notes: start with the custom class family, then the bulk `defm ""` expansions that synthesize many `sf_vc_*` names, then the more concrete extension groups: exponent helpers, MACs, clip ops, tile state ops, and matrix multiply.

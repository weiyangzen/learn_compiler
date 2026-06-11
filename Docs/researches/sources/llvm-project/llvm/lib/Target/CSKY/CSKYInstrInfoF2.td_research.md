# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfoF2.td

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfoF2.td`
- Purpose: TableGen definitions for newer FPUv3-style floating-point instructions, including scalar arithmetic, fused operations, loads/stores, compare/select, and conversion pipelines.
- Important symbols/configuration: defines FPUv2 register-sequence operands `regseq_f2`/`regseq_d2`, `FPR32Op`/`FPR64Op`, `f2FSEL`, `f2FCMP*`, `f2FF*` conversion families, and many `HasFPUv3_SF`/`HasFPUv3_DF` gated patterns.
- Dependencies: includes `CSKYInstrFormatsF2.td`; reuses main-file load/store pattern multiclasses, `CSKY_BITCAST_*` nodes from F1, and integer compare/branch instructions for condition propagation.
- Integration role: this is the newer FP lowering surface for v3 hardware, especially around fused multiply-add/subtract, zero-compare opcodes, and FP select lowering directly into `f2FSEL`.
- Risks: the file mixes semantic conversions (`sint_to_fp`, `fp_to_sint`) with representation moves (`fmtvr`, `fmfvr`) and with multiple rounding modes; regressions here would likely be silent miscompiles. Zero-compare select patterns intentionally swap true/false operands in some cases, which is easy to break.
- Study notes: group the file mentally into arithmetic, memory, move/bitcast, conversion, and compare/select blocks; otherwise the large number of `f2`-prefixed opcodes is hard to track.

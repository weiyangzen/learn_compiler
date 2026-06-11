# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfoF1.td

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfoF1.td`
- Purpose: TableGen definitions for CSKY floating-point v1/v2-style instruction sets, including arithmetic, conversions, loads/stores, compare/branch/select lowering, and GPR/FPR bitcasts.
- Important symbols/configuration: defines `CSKY_BITCAST_TO_LOHI` and `CSKY_BITCAST_FROM_LOHI`, FP immediate xforms, FPU constant-pool operand `fconstpool_symbol`, FPU register-sequence operands, and large predicate-gated families like `HasFPUv2_SF` and `HasFPUv2_DF`.
- Dependencies: includes `CSKYInstrFormatsF1.td`; reuses generic branch/select machinery from the main instruction file and relies on integer-side `BT32`, `BF32`, `MVC32`, `MVCV32`.
- Integration role: bridges LLVM floating DAG ops to older CSKY FP encodings while reusing the integer condition-code machinery. It also defines how FP values move to/from GPRs for ABI and lowering purposes.
- Risks: FP compare lowering is dense and duplicated across ordered/unordered cases; mistakes here would show up as wrong NaN semantics or inverted select/branch behavior. Some double-precision register moves are `isCodeGenOnly`, so assembly/parser behavior differs from generated code paths.
- Study notes: the `BRCond_Bin*` multiclasses are the core logic for FP comparisons; read them before scanning the many instantiated condition-code cases.

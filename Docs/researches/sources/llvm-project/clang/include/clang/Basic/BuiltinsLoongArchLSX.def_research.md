# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchLSX.def

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchLSX.def`
This `.def` file is a flat builtin registry for LoongArch LSX vector intrinsics. Every entry is a `TARGET_BUILTIN(name, prototype, attrs, features)` and most are gated by `lsx`, with a small subset additionally requiring `frecipe`.

Important symbols/configuration:
- `TARGET_BUILTIN` is the only active declaration mechanism here.
- Prototype strings encode vector lane widths and signedness directly, e.g. `V16Sc`, `V8Us`, `V4f`, `V2d`, plus scalar pointer/immediate forms like `vC*`, `Ii`, `IUi`, `Ui`.
- Feature gating is mostly `"lsx"`; `__builtin_lsx_vfrecipe_*` and `__builtin_lsx_vfrsqrte_*` use `"lsx,frecipe"`.

Dependencies/integration role:
- Intended to be included by another builtin-generation context that defines `TARGET_BUILTIN`.
- It is the source of truth for Clang’s LSX builtin spellings, type signatures, and target feature checks.
- Coverage is broad: integer arithmetic, saturating ops, widening/narrowing ops, shifts/rotates, compares, loads/stores, lane insert/extract, mask/bit ops, floating-point ops, reductions/branch-like predicates.

Risks:
- The file is large and repetitive; copy/paste drift is the main maintenance risk.
- Type strings are dense and easy to get wrong, especially signed/unsigned widening families and mixed-sign variants like `_bu_b`, `_du_d`.
- Feature gating errors would silently mis-expose instructions to the frontend.
- Immediate semantics are only visible as scalar integer parameters here; range validation is not expressed in this file.

Study notes:
- Read by opcode family, not linearly: arithmetic, widening, shifts, compares, memory, floating-point.
- Naming is systematic: suffixes encode element width and signedness; `ev/od` means even/odd lanes, `wev/wod` widening even/odd, `sat/ss/avg/avgr` map closely to instruction classes.
- Cross-checking similar LSX/MIPS MSA families is useful because many signatures mirror common SIMD patterns.

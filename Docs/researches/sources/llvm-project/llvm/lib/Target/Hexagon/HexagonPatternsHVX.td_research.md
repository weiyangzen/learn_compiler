# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPatternsHVX.td

Source group: `group-006514-b3246b3f08e9`
Grouped report: `Docs/researches/groups/group-006514-b3246b3f08e9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPatternsHVX.td`

- Purpose: HVX-specific SelectionDAG patterns for vector and predicate-vector instruction selection. It covers HVX loads/stores, casts, splats, widening/narrowing arithmetic, vector shifts/funnel shifts, compares/selects, saturates, floating-point modes, and Q-register predicate operations.
- Important symbols/config: type leaves like `HVI8/HVI16/HVI32`, `HWI*`, `HQ*`, helpers `Combinev`, `Combineq`, `LoVec/HiVec`, `Q2V/V2Q`, and HVX custom nodes such as `HexagonVEXTRACTW`, `HexagonVINSERTW0`, `HexagonQCAT/QTRUE/QFALSE`. Behavior is strongly gated by predicates including `UseHVX`, `UseHVX64B/128B`, `UseHVXV60/62/66/68/69/73/81`, `UseHVXFloatingPoint`, `UseHVXQFloat`, and `UseHVXIEEEFP`.
- Dependencies: builds on generic helpers from `HexagonPatterns.td` (`NopCast_pat`, `OpR_RR_pat`, `AccRRR_pat`, `MinMax_pats`, `HexagonVASL/VASR/VLSR`, `HexagonMFSHL/MFSHR`, `valignaddr`, `ftoi`, `ToI32`). It also depends on HVX register classes (`HvxVR/HvxWR/HvxQR`) and many HVX opcodes defined elsewhere.
- Integration role: this file is the main bridge from legalized vector IR to HVX machine instructions and pseudos. It selects aligned vs unaligned vector memory ops, encodes qfloat vs IEEE FP behavior, and maps widening/truncation idioms to packed HVX instructions and shuffles.
- Risks: several patterns depend on alignment classification (`alignedload/store`, `valignaddr`), vector length (`HwLen2`, `IsVecOff`), and subtle subtarget semantic differences, especially for `Mfshl/Mfshr` and floating-point mode selection. The same IR operation may map differently under qfloat vs IEEE FP, so predicate mismatches can silently change semantics.
- Study notes: read this after the core pattern file, since it reuses many generic helpers. The most important areas are the load/store multiclasses, the widening multiply/add patterns using `VShuff`/`VDeal`, and the floating-point sections where V68/V81 features split behavior across qfloat, IEEE FP, and BF16 support.

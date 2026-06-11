# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedExynosM4.td

Source group: `group-006413-47991ab5ee82`
Grouped report: `Docs/researches/groups/group-006413-47991ab5ee82_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedExynosM4.td`
- Purpose: defines the Exynos M4 scheduler, again using a coarse alias layer plus a detailed override layer, but with a richer resource breakdown than M3.
- Important configuration: `ExynosM4Model` uses `IssueWidth = 6`, `MicroOpBufferSize = 228`, `LoopMicroOpBufferSize = 48`, `LoadLatency = 4`, `MispredictPenalty = 16`, and `CompleteModel = 1`. Unsupported features match the same broad exclusions as M3.
- Resource model: integer side includes `M4UnitA/C/D/E/B`; load/store splits into separate `L0/S0` plus `M4PipeLS` with nested `L1/S1`; FP/vector side uses three FP pipes with grouped FMAC/FADD/FCVT/div/sqrt/store/vector ALU/horizontal/misc/crypto/shuffle/shift units. Compared with M3, M4 distinguishes more half-precision-capable subgroup resources (`...H` groups) and a dedicated CRC unit `M4UnitE`.
- Key symbols: `M4WriteA*`, `M4WriteL*`, `M4WriteS*`, `M4WriteNEON*`, `M4WriteFMAC*`, `M4WriteFCVT*`, `M4WriteFDIV*`, and `M4WriteFSQR*` form the main latency/resource taxonomy. Predicate variants like `M4WriteAU/AV/AX/AY`, `M4WriteLX/LY/SX`, `M4WriteVSTY`, and `M4WriteNEONZ` encode idiom detection, scaled addressing, Q-form differences, and special copy/reset cases.
- Dependencies: depends on the same LLVM TableGen scheduler framework and AArch64 abstract write/read types as the other files, plus Exynos-specific predicates such as `ExynosArithPred`, `ExynosLogicExPred`, `ExynosResetPred`, `ExynosScaledIdxPred`, `ExynosQFormPred`, and `ExynosFPPred`.
- Integration role: supplies the generic scheduler aliases first, then a dense set of `InstRW` overrides covering scalar FP, ASIMD integer/FP, element loads/stores, crypto, and CRC. Relative to M3, the fine model pays more attention to half-precision distinctions and horizontal/vector micro-op decomposition.
- Risks: complexity is high and several comments expose fragility, notably `FIXME: M4WriteAX crashes TableGen` for some aliases; the abundance of closely related half-precision/full-precision resource classes increases maintenance burden and makes regex mismatches more likely; mixed use of grouped vs single-unit resources can make port-pressure reasoning non-obvious.
- Study notes: compare this file directly against `AArch64SchedExynosM3.td`. The overall structure is similar, but M4 adds more specialized resources, more differentiated FP/ASIMD latencies, and a clearer split between half-precision and wider forms, which is likely where most behavioral differences live.

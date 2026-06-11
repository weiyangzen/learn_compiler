# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedC1Nano.td

Source group: `group-006412-8b388cf08d7f`
Grouped report: `Docs/researches/groups/group-006412-8b388cf08d7f_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedC1Nano.td`

- Purpose: defines the LLVM AArch64 scheduling model for Arm C1-Nano, using TableGen `SchedMachineModel`, `ProcResource`, `WriteRes`, `ReadAdvance`, `SchedAlias`, and `InstRW` records to drive post-RA scheduling and instruction cost heuristics.
- Core machine config: `C1NanoModel` marks the core as in-order with `MicroOpBufferSize = 0`, `IssueWidth = 3`, `LoadLatency = 3`, `PostRAScheduler = 1`, and `CompleteModel = 1`. `UnsupportedFeatures` explicitly excludes SME-derived features plus `HasSVE2p1`, `HasSVEB16B16`, `HasCPA`, and `HasCSSC`.
- Resource model: explicit integer, load/store, branch, PAC, FP/ASIMD/SVE, and multicycle units (`C1NanoUnitALU0/1`, `MAC`, `Div`, `LdSt`, `Ld1`, `B`, `PAC`, `VALU0/1`, `VMAC0/1`, `VMC`). `ProcResGroup`s such as `C1NanoUnitALU`, `Ld`, `VALU`, and `VMAC` let one schedule class target interchangeable pipelines.
- Important modeling pattern: the file builds a large library of reusable write classes (`C1NanoWrite_*`) with latency and `ReleaseAtCycles`, then assigns them to opcode families via `InstRW`. This is the dominant integration surface with the rest of the AArch64 backend.
- Special handling: `SchedWriteVariant` is used for idiom-sensitive costs, e.g. `EXTR` used as `ROR`, `UBFM`/`SBFM` aliases, shifted-register arithmetic, and compare-as-zero cases. `ReadAdvance` plus dedicated forwarded write classes model bypasses such as `ADRP`+`LDR` and SIMD MAC accumulator forwarding.
- Coverage: beyond base integer/FP loads, stores, branches, and ALU ops, the file models PAC, tag instructions, MOPS, crypto, ASIMD, SVE predicate ops, SVE integer/FP/BF16, gather/scatter loads/stores, and reduction/matrix-like instructions. It is effectively a broad per-instruction timing table.
- Integration role: this file is consumed by LLVM TableGen and depends on predeclared AArch64 scheduler symbols and predicates visible here by name, such as `WriteI`, `WriteLD`, `ReadVMACAccum`, `SMEUnsupported.F`, `IsRORImmIdiomPred`, `RegShiftedPred`, and many instruction defs matched by `instrs`/`instregex`.
- Risks: the model is heavily manual and regex-driven, so naming drift in instruction defs or missing variants will silently leave gaps. Several comments admit approximation or workarounds, e.g. duplicated `VMC` groups to fake throughput and TODOs for special ASIMD store cases.
- Audit candidates visible in this file: `IssueWidth = 3` conflicts with the “dual-issues” comment; `C1NanoWrite_0c_1VALU` actually uses `C1NanoUnitALU`; `C1NanoWrite_23c_25r_2VALU` encodes `Latency = 32` despite its name. These may be intentional, but they are the first places to verify against the optimization guide.
- Study notes: read top-down. First understand the machine/resource inventory, then the reusable `C1NanoWrite_*` classes, then forwarding via `ReadAdvance`, and only after that the long `InstRW` mapping blocks. The SVE/ASIMD sections reuse the same few latency templates repeatedly.

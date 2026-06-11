# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedC1Premium.td

Source group: `group-006412-8b388cf08d7f`
Grouped report: `Docs/researches/groups/group-006412-8b388cf08d7f_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedC1Premium.td`

- Purpose: defines the LLVM scheduling model for C1 Premium processors, again via TableGen scheduling primitives, but for a much wider out-of-order core.
- Core machine config: `C1PremiumModel` sets `IssueWidth = 10`, `MicroOpBufferSize = 320`, `LoadLatency = 4`, `MispredictPenalty = 10`, `LoopMicroOpBufferSize = 16`, and `CompleteModel = 1`. `UnsupportedFeatures` excludes SME-related items plus `HasMOPS` and `HasMOPS_GO`, unlike the Nano file which explicitly models MOPS.
- Resource model: ports are split finely into branch (`C1PUnitB`), six simple integer pipes (`S0`-`S5`), two mixed integer pipes (`M0/M1`), two FP/ASIMD pipes (`V0/V1`), multiple load/store resources (`LS0`, `LS1`, `L23`, `D`), plus `CME` and `Flg`. Groups such as `C1PUnitI`, `I4`, `M`, `L`, `SA`, `V`, and `V01` abstract common placement choices.
- Important modeling pattern: the file defines a very large catalog of `C1PWrite_*` classes to express latency plus port pressure, including multi-resource entries that approximate multi-uop or split-MOP behavior. This is more port-centric and superscalar-aware than the Nano model.
- Dynamic variants: `SchedWriteVariant` is used for cheap shift/immediate cases (`C1PWrite_ArithI`, `ArithI_1Flg`, `ArithIE`), `EXTR` idioms, Q-form-sensitive FP loads/stores (`C1PWrite_LdrQ`, `StrQ`), predicate compares, and width-dependent integer latencies.
- Forwarding/bypass modeling is a major feature: many `C1PWr_*` / `C1PRd_*` pairs encode reduced read latencies for FMAs, vector MACs, dot products, predicate operations, CRC, BF16 matrix/dot ops, and SVE accumulators. This is the main difference from a naive latency table.
- Coverage: the file schedules scalar integer/FP, PAC, tag ops, ASIMD integer/FP/BF16, crypto, SVE predicate/integer/FP/BF16, and SVE load/store/gather/scatter instructions through explicit `InstRW` mappings.
- Integration role: like the Nano file, this is backend glue between generic AArch64 instruction/write/read classes and a concrete microarchitecture. It depends on named scheduler predicates and opcode defs already established elsewhere in LLVM AArch64 TableGen.
- Risks: the write-class space is extremely large and repetitive, so maintenance errors can hide in near-duplicate definitions or regexes. Several mappings are documented as assumptions because the software optimization guide does not specify them, especially some SVE gather/scatter and prefetch cases.
- Another practical risk: MOPS is explicitly unsupported here, so any Premium configuration using those features must rely on some other model or remain incomplete.
- Study notes: the fastest way to understand this file is to separate it into four layers: machine config, port/resource taxonomy, reusable `C1PWrite_*` and forwarded `C1PWr_*`/`C1PRd_*` classes, then opcode-family `InstRW` assignments. Compared with Nano, Premium spends far more effort on bypasses and mixed-resource issue pressure.

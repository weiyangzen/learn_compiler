# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SIMDInstrOpt.cpp

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SIMDInstrOpt.cpp`

- **Purpose:** Machine-level AArch64 optimization pass that rewrites a small set of high-latency SIMD forms into cheaper instruction sequences based on scheduling-model latency.
- **Important symbols:** `AArch64SIMDInstrOptImpl`, `shouldReplaceInst`, `shouldExitEarly`, `reuseDUP`, `optimizeVectElement`, `optimizeLdStInterleave`, `processSeqRegInst`, and the `IRT` replacement table. `NumModifiedInstr` tracks effectiveness.
- **Dependencies/configuration:** Uses `TargetSchedModel` and `MCInstrDesc` latency only; cache keys are `(opcode, CPU string)` for replacement decisions and CPU string alone for interleave early-exit. Relies on `AArch64InstrInfo` opcodes and register classes like `FPR64RegClass`/`FPR128RegClass`.
- **Integration role:** Runs as a `MachineFunctionPass`/new-PM machine pass after MIR exists. It rewrites indexed floating-point vector ops into `DUP + non-indexed op`, and rewrites `ST2`/`ST4` interleaved stores into `ZIP* + STP`.
- **Risks/quirks:** Profitability is latency-only; it ignores throughput, code size, register pressure, and spill side effects. `reuseDUP` only scans backward in the same basic block, so reuse is intentionally local. Despite “Load/Store Interleaving” naming, visible transformations only cover `ST2` and `ST4`.
- **Study notes:** The pass is intentionally narrow and hardcoded. Read `IRT` first to see supported store rewrites, then `optimizeVectElement` for the indexed-op rewrite shape, then `run()` to see how the two subpasses are sequenced and old instructions erased afterward.

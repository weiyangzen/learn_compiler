# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRISelLowering.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRISelLowering.cpp`
- Purpose: core AVR `TargetLowering` implementation for SelectionDAG legalization, custom lowering, calling convention assignment, pseudo expansion via custom inserters, and inline asm constraint handling.
- Important symbols/configuration: `AVRTargetLowering` constructor marks many ops as `Custom` or `Expand`, especially shifts, comparisons, `BR_CC`/`SETCC`/`SELECT_CC`, `VASTART`, `INLINEASM`, div/rem, atomics, varargs, and address nodes. It also sets AVR register classes, boolean representation, stack pointer save/restore register, alignment, and disables jump tables by setting minimum entries to `UINT_MAX`.
- Key lowering logic: `LowerShifts` is the densest path, with special handling for constant/non-constant 8/16/32-bit shifts and rotate optimizations using AVR-specific DAG nodes like `SWAP`, `LSLBN`, `ASRWN`, `LSLW`. `getAVRCmp` rewrites compares to exploit AVR flags, constant folding, and `TST`-based sign checks. `LowerDivRem` routes signed/unsigned div/rem pairs to runtime libcalls returning `{quot, rem}` structs.
- Calling convention integration: `analyzeArguments` and `analyzeReturnValues` encode AVR ABI register packing rules, including “all-or-stack” argument placement for aggregates, tiny-core register subsets, and even-byte rounding. `LowerFormalArguments`, `LowerCall`, `LowerCallResult`, and `LowerReturn` wire that ABI into DAG call/return nodes.
- Machine-level integration role: `EmitInstrWithCustomInserter` expands pseudo shifts, selects, mul cleanup, zero-register copies, and atomic RMW sequences into explicit CFG/instruction sequences. This bridges TableGen pseudos from `AVRInstrInfo.td` into real machine code.
- Dependencies: heavily depends on `AVRSubtarget` for feature gating and special registers, `AVRMachineFunctionInfo` for varargs/interrupt metadata, `AVRInstrInfo`/TableGen-generated opcodes via `AVR` namespace, and `AVRISD` custom DAG nodes declared elsewhere.
- Risks: this file encodes many AVR-specific correctness assumptions in ad hoc rewrites. Fragile areas include shift amount corner cases, compare rewrites around overflow/wrap, stack argument store ordering, program-memory indexed addressing restrictions, and preserving the architectural zero register around inline asm, interrupts, and multiplication.
- Study notes: read in three passes: constructor legality table, compare/shift lowering, then ABI/custom inserter sections. Most backend behavior is explained by matching `AVRISD::*` nodes here to patterns/pseudos in `AVRInstrInfo.td`.

# Research: sources/llvm-project/llvm/lib/CodeGen/PeepholeOptimizer.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PeepholeOptimizer.cpp`
Purpose: implements a broad machine-level peephole optimization pass spanning extension reuse, compare elimination, select simplification, load folding, immediate folding, copy/bitcast rewriting, redundant copy removal, recurrence commuting around loop-header PHIs, and cleanup of non-allocatable physical-register copies.

Important symbols/configuration: command-line knobs include `aggressive-ext-opt`, `disable-peephole`, `disable-adv-copy-opt`, `disable-non-allocatable-phys-copy-opt`, `rewrite-phi-limit`, and `recurrence-chain-limit`; the `Rewriter` hierarchy (`CopyRewriter`, `InsertSubregRewriter`, `ExtractSubregRewriter`, `RegSequenceRewriter`, `UncoalescableRewriter`) abstracts copy-like rewrites; `ValueTracker` and `ValueTrackerResult` trace copy-related provenance through copies, bitcasts, subreg ops, and PHIs; `optimizeExtInstr`, `optimizeCmpInstr`, `optimizeCoalescableCopy`, `optimizeUncoalescableCopy`, `foldLoadInto`, `foldImmediate`, `foldRedundantCopy`, `foldRedundantNAPhysCopy`, and `optimizeRecurrence` are the main transforms.

Dependencies: depends on `TargetInstrInfo` and `TargetRegisterInfo` for almost every optimization hook, plus `MachineRegisterInfo`, optional dominator tree for aggressive extension reuse, and loop info for recurrence handling. It also uses `MachineFunction::Delegate` callbacks to keep internal copy-tracking state coherent across instruction mutation.

Integration role: late SSA-stage machine cleanup and profitability pass, intended to simplify/register-bank-friendlify code before later allocation/scheduling stages.

Risks: this file mixes many independent transforms with local invariants. Several optimizations are intentionally conservative: no physical-reg source chasing in `findNextSource`, bounded PHI recursion, no SUBREG_TO_REG rewrites in unsafe cases, and many early exits when subreg composition or regclass constraints are uncertain. Since it mutates instructions in-place while iterating, correctness depends on `LocalMIs`, delegate callbacks, and careful kill-flag clearing.

Study notes: read `run()` first to see actual pass ordering, because transforms enable each other. `ValueTracker` is the core abstraction for the copy-rewrite family; recurrence optimization is a separate loop-header niche aimed at improving future PHI-copy coalescing.

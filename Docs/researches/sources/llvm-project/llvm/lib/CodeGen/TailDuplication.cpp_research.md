# Research: sources/llvm-project/llvm/lib/CodeGen/TailDuplication.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TailDuplication.cpp`
Purpose: pass wrappers around `TailDuplicator`, for normal and early/pre-regalloc tail duplication.

Important symbols/configuration:
- `TailDuplicateBaseLegacy` owns a `TailDuplicator`, optional `MBFIWrapper`, and `PreRegAlloc` mode.
- Requires MBPI, lazy MBFI, and PSI.
- Legacy pass variants:
  - `TailDuplicateLegacy` (`PreRegAlloc=false`)
  - `EarlyTailDuplicateLegacy` (`PreRegAlloc=true`, clears `NoPHIs` property)
- New PM template `TailDuplicatePassBase<DerivedT, PreRegAlloc>` mirrors the same loop.

Dependencies:
- `TailDuplicator`, branch probability, optional profile summary and MBFI.
- Machine pass manager/property modifier machinery.

Integration role:
- Thin orchestration layer that initializes `TailDuplicator` and repeatedly calls `tailDuplicateBlocks()` to a fixed point.

Risks:
- Profiling controls whether MBFI is even built/passed through.
- Because duplication runs to convergence in a loop, profitability inside `TailDuplicator` must prevent pathological growth.

Study notes:
- Most real logic is in `TailDuplicator.cpp`; this file is mainly pass plumbing and PM compatibility.

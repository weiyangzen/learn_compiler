# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFISelLowering.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFISelLowering.h`
Declares the BPF target lowering surface and documents the backend’s main lowering invariants. Important members are feature booleans (`HasAlu32`, `HasJmp32`, `HasJmpExt`, `HasMovsx`, `AllowsMisalignedMemAccess`) and the large set of custom lowering helpers mirrored by the `.cpp`. It also encodes several verifier-sensitive policies directly in overrides: no global offset folding, no SelectionDAG load-width reduction, free trunc/zext rules for ALU32 mode, `getOptimalMemOpType`, and custom inserter entry points. Study this header as the map of which LLVM lowering hooks BPF actually overrides and where verifier constraints are enforced.

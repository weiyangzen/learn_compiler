# Research: sources/llvm-project/bolt/lib/Passes/ValidateInternalCalls.cpp

## Purpose
This file implements `ValidateInternalCalls`, a validation pass for functions containing call instructions whose target is a basic block inside the same function. It distinguishes supported PC-materialization or internal-call patterns from unsupported cases and marks unsafe functions as ignored.

## Important APIs and Data Structures
Important methods are `runOnFunctions`, `analyzeFunction`, `fixCFGForPIC`, `fixCFGForIC`, and `hasTailCallsInRange`. The local helper `getInternalCallTarget` identifies internal call instructions. The file defines `StackPointerTrackingForInternalCalls`, a specialized stack-pointer data-flow analysis that treats internal calls as stack pushes and returns as stack pops.

The pass also uses `ReachingInsns`, `ReachingDefOrUse`, `DataflowInfoManager`, `FrameIndexEntry`, register bit vectors, and instruction annotations from `MCPlusBuilder`.

## Control Flow
`runOnFunctions` first scans all functions for internal calls. Any function needing validation is marked non-simple and configured to preserve NOPs. Non-X86 or non-relocation mode returns after this marking phase.

For X86 relocation mode, `analyzeFunction` first calls `fixCFGForPIC`, which splits blocks at internal calls and treats each internal call as an unconditional jump to its internal target. It then repeatedly calls `fixCFGForIC`, which uses specialized stack tracking and reaching instructions to connect returns from internal callees back to the caller's next block when stack states match. Remaining unprocessed internal calls are treated as PIC-style return-address computations: the target instruction must load the return address from `[SP]`, the returned register uses must evaluate to offsets inside the function, and functions with tail calls are rejected.

## Dependencies
The file depends on `ValidateInternalCalls.h`, `BinaryBasicBlock`, `DataflowInfoManager`, `FrameAnalysis`, `RegAnalysis`, `StackPointerTrackingBase`, `ReachingInsns`, and target instruction helpers for call, return, stack access, and stack expression evaluation.

## Integration Points
The pass protects later optimization by calling `Function.setIgnored()` for functions with unsupported internal calls. It mutates CFG edges while validating, clears annotations afterward, and uses `setSimple(false)`/`setPreserveNops(true)` to prevent unsafe simplifications before validation completes.

## Risks
The analysis is intentionally conservative but mutates CFG during validation. Incorrect call/return matching could introduce extra edges; the comments acknowledge conservative edges for nested or unrelated internal calls. PIC validation depends on precise stack-access recognition and stack-offset expression evaluation. Tail calls mixed with unprocessed internal calls are rejected to avoid ambiguous control flow.

## Test and Build Signals
Runtime signals include `BOLT-WARNING: internal call detected ...` and a warning listing ignored functions when validation fails. Tests should cover PIC return-address idioms, true internal call/return patterns, nested internal calls, mismatched stack offsets, target instructions that are not `[SP]` loads, out-of-range PIC references, tail-call rejection, non-X86 behavior, and non-relocation-mode early return.

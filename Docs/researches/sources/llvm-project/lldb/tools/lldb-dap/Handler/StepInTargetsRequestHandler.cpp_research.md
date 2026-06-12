# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/StepInTargetsRequestHandler.cpp

## Purpose
This handler implements DAP `stepInTargets`, scanning the current source line's instructions for call instructions that LLDB can step into by name.

## Important APIs/Data Structures
- `StepInTargetsRequestHandler::Run` returns `StepInTargetsResponseBody`.
- `dap.step_in_targets` caches instruction-address IDs to resolved function names.
- `dap.GetLLDBFrame` resolves the frame ID supplied by stack trace.
- `lldb::SBInstructionList`, `SBInstruction`, and `InstructionControlFlowKind` inspect instructions.
- `StepInTarget` carries the DAP-visible target ID and label.

## Control Flow
The handler requires a stopped process, clears the previous target cache, and resolves the requested frame. It reads instructions from the frame PC through the contiguous same-line address range. For each valid instruction, it keeps only call-flow instructions, parses the operand as a target address, resolves that address, and requires a valid function symbol context. Resolved function names become protocol targets and cache entries keyed by the call instruction address.

## Dependencies
The file uses adapter state from `DAP.h`, protocol request definitions, LLDB instruction/address/symbol-context APIs, and `DAPError`/`NotStoppedError` error types.

## Integration Points
The returned IDs are consumed by `stepIn` as `targetId`. The cache is deliberately adapter-local and short-lived, tied to the current stopped location.

## Risks
The implementation notes that only x86/x64 currently support control-flow kind, so other architectures may return no targets. Operand parsing assumes the call operand is a direct integer address and skips indirect or symbolic forms. LLDB `ThreadPlanStepInRange` requires debug-info-backed functions, so targets without function debug info are omitted.

## Test/Build Signals
Useful tests include direct calls on the current line, frames with no calls, invalid frames, non-stopped process behavior, and architectures or instruction formats without parseable direct operands. Build coverage depends on LLDB instruction control-flow APIs.

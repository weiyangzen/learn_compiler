# Research: sources/llvm-project/lldb/source/API/SBInstruction.cpp

## Purpose
`SBInstruction.cpp` implements the public instruction wrapper for disassembled instructions. It preserves instruction and disassembler lifetime, exposes textual fields, byte data, control-flow classification, emulation hooks, and formatted dumping.

## Important APIs/data structures
The private `InstructionImpl` stores both `DisassemblerSP` and `InstructionSP` so an `SBInstruction` remains usable after a temporary `SBInstructionList` is destroyed. Public APIs include `GetAddress`, `GetMnemonic`, `GetOperands`, `GetComment`, `GetControlFlowKind`, `GetByteSize`, `GetData`, `DoesBranch`, `HasDelaySlot`, `CanSetBreakpoint`, `GetDescription`, `Print`, `EmulateWithFrame`, `DumpEmulation`, `TestEmulation`, and `GetVariableAnnotations`.

## Control flow
Methods fetch the underlying `InstructionSP` from `m_opaque_sp`. Textual and control-flow APIs optionally lock the target API mutex and build an `ExecutionContext` from `SBTarget`. Dumping resolves a symbol context from the instruction address's module and calls `Instruction::Dump`. Emulation with a frame calculates execution context, obtains architecture, and invokes `Instruction::Emulate` with frame-based memory/register callbacks. `TestEmulation` creates a `PseudoInstruction` if needed.

## Dependencies
Dependencies include `Disassembler`, `Instruction`, `Module`, `Target`, `ExecutionContext`, `StackFrame`, `EmulateInstruction`, `DataExtractor`, `HostInfo`, `SBAddress`, `SBFrame`, `SBTarget`, `SBStream`, `SBFile`, and structured data.

## Integration points
`SBInstruction` is produced by `SBInstructionList`, `SBFunction::GetInstructions`, and target disassembly APIs. It links disassembly output with address resolution, breakpoint viability, emulation, and variable annotations.

## Risks
Target-dependent strings may vary with execution context and process state. Returned C strings are const-string pooled. Emulation requires a valid frame and target architecture. `GetData` ignores the `SBTarget` parameter, which is API-compatible but potentially surprising. `TestEmulation` mutates invalid instructions into pseudo-instructions.

## Test/build signals
Tests should cover temporary list lifetime, mnemonic/operand/comment lookup, control-flow classification, printing, data extraction, breakpoint eligibility, and emulation paths. Build signals include changes to `Instruction`, `Disassembler`, emulation callback signatures, and target mutex behavior.

# Research: sources/llvm-project/lldb/tools/lldb-dap/InstructionBreakpoint.cpp

## Purpose
This file implements the adapter's instruction-breakpoint wrapper. It translates DAP instruction breakpoint fields into an LLDB address breakpoint.

## Important APIs/Data Structures
- `InstructionBreakpoint::InstructionBreakpoint` initializes the inherited `Breakpoint` condition/hit-condition state and computes the final instruction address.
- `protocol::InstructionBreakpoint::instructionReference` is parsed as an integer address.
- `protocol::InstructionBreakpoint::offset` is added to the parsed address.
- `SetBreakpoint` creates an LLDB address breakpoint through `SBTarget::BreakpointCreateByAddress`.

## Control Flow
Construction starts with `LLDB_INVALID_ADDRESS`, reads the protocol instruction reference as an integer with auto radix, stores the optional offset, and adds that offset to the parsed address. `SetBreakpoint` creates a target breakpoint at the computed address, stores it in `m_bp`, and then delegates common breakpoint configuration to `Breakpoint::SetBreakpoint`.

## Dependencies
The file depends on `InstructionBreakpoint.h`, `DAP.h`, LLDB breakpoint/target APIs, and `llvm::StringRef` parsing.

## Integration Points
`SetInstructionBreakpointsRequestHandler` constructs and updates these objects in `dap.instruction_breakpoints`. The inherited `Breakpoint` behavior handles condition, hit condition, verification, and protocol conversion.

## Risks
Parsing failure is not explicitly checked, so an invalid instruction reference can leave the base invalid address value and still add the offset. Address-plus-offset arithmetic can wrap. The object assumes the protocol reference is suitable for LLDB load-address breakpoint creation.

## Test/Build Signals
Tests should cover decimal and hexadecimal instruction references, offsets, invalid strings, and protocol conversion after breakpoint creation. Build coverage requires `Breakpoint` and LLDB target breakpoint APIs.

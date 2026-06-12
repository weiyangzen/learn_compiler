# Research: sources/llvm-project/lldb/tools/lldb-dap/InstructionBreakpoint.h

## Purpose
This header declares the adapter-side `InstructionBreakpoint` class used to represent DAP instruction breakpoints backed by LLDB address breakpoints.

## Important APIs/Data Structures
- `InstructionBreakpoint` derives from `Breakpoint`.
- The constructor accepts `DAP &` and `protocol::InstructionBreakpoint`.
- `SetBreakpoint` creates the LLDB-side breakpoint.
- `GetInstructionAddressReference` exposes the computed address key.
- `m_instruction_address_reference` and `m_offset` store parsed protocol address state.

## Control Flow
The header only declares behavior. Runtime flow is construction from protocol input, optional insertion/update in the DAP breakpoint map, then `SetBreakpoint` for first-time LLDB installation.

## Dependencies
The header depends on `Breakpoint.h`, `DAPForward.h`, protocol types, and LLDB address typedefs. It exposes only forward-compatible adapter state, not LLDB implementation details beyond address types.

## Integration Points
The class is consumed by the instruction-breakpoint request handler and inherits common breakpoint operations such as update and protocol serialization from `Breakpoint`.

## Risks
The public key accessor returns the computed address, so map identity and deletion depend on this address being valid and stable. The offset member is protected but not exposed, so callers cannot distinguish a raw reference from a reference-plus-offset except through the final address.

## Test/Build Signals
Header build coverage should confirm inclusion from request handlers and correct linkage with `InstructionBreakpoint.cpp`. Behavioral tests should focus on construction, address-key stability, and inherited breakpoint behavior.

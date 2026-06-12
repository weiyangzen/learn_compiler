# Research: sources/linux/arch/arm64/kernel/trace-events-emulation.h

## Purpose
- Defines the tracepoint schema for arm64 instruction emulation events.
- Gives emulation code a standard tracing surface for recording which instruction was emulated and at what address.

## Important APIs/Data Structures
- `TRACE_EVENT(instruction_emulation, ...)` records a string instruction name and a `u64` address.
- Trace fields are `__string(instr, instr)` and `__field(u64, addr)`.

## Control Flow
- This file is declarative: tracing call sites elsewhere emit `instruction_emulation` events, and the trace infrastructure expands the macros into descriptors and helper code.
- `TP_fast_assign` copies the instruction string and address into the trace entry.

## Dependencies
- Depends on the generic Linux tracepoint infrastructure and `trace/define_trace.h`.

## Integration Points
- Included by arm64 emulation code that needs low-overhead observability for deprecated or trapped instruction handling.
- Produces trace output in the dedicated `emulation` trace system.

## Risks
- String-based trace payloads are human-friendly but not strongly typed; producers must keep instruction labels stable enough for analysis tools.
- Header misuse can cause duplicate-trace-definition problems if include guards and `TRACE_INCLUDE_*` conventions are not respected.

## Test/Build Signals
- Uses the standard two-phase trace header pattern with `TRACE_HEADER_MULTI_READ` and `define_trace.h`.
- `TP_printk("instr=\"%s\" addr=0x%llx", ...)` gives an immediate runtime format for trace consumers.

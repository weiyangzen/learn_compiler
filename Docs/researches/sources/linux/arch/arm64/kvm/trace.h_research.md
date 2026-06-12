# Research: sources/linux/arch/arm64/kvm/trace.h

## Purpose
This is the thin aggregation header for arm64 KVM tracepoint definitions. It exists to expose one stable local include that pulls in both general arm64 KVM trace events and exit/sysreg-specific trace events.

## Important APIs/data structures
- Includes `trace_arm.h` for general arm64 KVM trace events.
- Includes `trace_handle_exit.h` for exit-path and sysreg/debug trace events.
- No standalone data structures or functions are defined here.

## Control flow
- There is no runtime control flow in this file. The preprocessor include chain causes tracepoint declarations to be visible to translation units that include `trace.h`.

## Dependencies
- Depends entirely on `trace_arm.h` and `trace_handle_exit.h`.
- Uses standard Linux tracepoint include guards and trace generation conventions indirectly through those headers.

## Integration points
- `sys_regs.c` includes this header to gain access to local KVM trace events without directly naming both trace headers.
- Any other arm64 KVM compilation unit can include this wrapper to keep tracing includes consistent.

## Risks
- Minimal direct risk, but changing included subheaders or include order can affect tracepoint generation and duplicate-definition behavior.
- Because Linux trace headers have strict `TRACE_INCLUDE_*` requirements, wrapper misuse can produce subtle build failures if the subheaders are restructured incorrectly.

## Test/build signals
- Build signal: successful compilation and tracepoint generation confirm the wrapper still matches the underlying trace header layout.
- Runtime signal: none directly; signals appear through tracepoints declared in the included headers.

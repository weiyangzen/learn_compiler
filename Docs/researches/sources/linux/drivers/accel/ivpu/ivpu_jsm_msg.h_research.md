# Research: sources/linux/drivers/accel/ivpu/ivpu_jsm_msg.h

## Purpose
`ivpu_jsm_msg.h` declares the IVPU JSM command wrapper API. It is the narrow interface other driver modules use to interact with firmware without constructing raw `vpu_jsm_msg` payloads themselves.

## Important APIs/data structures
- Exposes message helpers for doorbells, engine heartbeat/reset/preempt, dynamic debug, trace capability/configuration, context release, D0i3 entry, hardware-scheduling queue management, metric streaming, DCT control, and state dump.
- Includes `vpu_jsm_api.h`, so consumers gain access to protocol enums and `struct vpu_jsm_msg`.
- The only non-command helper is `ivpu_jsm_msg_type_to_str()`, used by logging and tracing.

## Control flow
- No executable logic lives here; the header defines the firmware-call surface for other modules.
- Callers typically use a request helper, branch on integer error status, and optionally consume decoded output fields written through pointer arguments.
- Functions with `struct vpu_jsm_msg *response` or scalar output pointers expose higher-level modules to selected firmware response payloads without making them parse IPC directly.

## Dependencies
- Depends on the shared JSM schema in `vpu_jsm_api.h`.
- Implicitly depends on `struct ivpu_device`, which is declared elsewhere and passed into every helper as the transport/context anchor.

## Integration points
- `ivpu_job.c`, `ivpu_pm.c`, and `ivpu_ms.c` are primary consumers.
- `ivpu_trace.h` uses the stringification helper for trace formatting.
- The header centralizes firmware command names, reducing direct protocol coupling in unrelated modules.

## Risks
- Because this header is broad, it can become a dependency magnet; adding new helpers here expands rebuild scope across much of the IVPU driver.
- Pointer-output contracts are not self-validating. Misuse by callers can still compile and fail only at runtime.
- Protocol-version incompatibilities in `vpu_jsm_api.h` propagate immediately to all consumers of this header.

## Test/build signals
- Build signal: successful compilation means the driver’s firmware-facing subsystems agree on JSM prototypes and response types.
- Validation focuses on integration: each declared helper should have at least one exercising call path in queue management, power management, tracing, or metric streaming.

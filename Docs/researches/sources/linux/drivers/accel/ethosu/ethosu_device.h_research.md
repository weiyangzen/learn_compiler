# Research: sources/linux/drivers/accel/ethosu/ethosu_device.h

## Purpose
- Defines the Ethos-U hardware register map, command opcodes, SRAM-region conventions, and the main `ethosu_device` structure shared across the driver.

## Important APIs/Data Structures
- Register offsets and bit masks for ID, status, reset, queue, protection, base-pointer, and AXI configuration registers.
- Command enum `enum ethosu_cmds` covers command-stream operations and parameter setters.
- Main runtime state: `struct ethosu_device`, including DRM device base, MMIO region, clocks, scheduler, in-flight job, fence state, SRAM pool, and cached NPU info.
- Helper macro: `to_ethosu_device()` and inline `ethosu_is_u65()`.

## Control Flow
- The header does not execute logic, but it defines the MMIO vocabulary used by reset, scheduler submission, IRQ handling, and command-stream validation.
- `struct ethosu_device` also defines the locking and scheduler fields shared between probe, runtime PM, and job execution.

## Dependencies
- Includes DRM scheduler and UAPI `ethosu_accel.h` types.
- Consumed by `ethosu_drv.c`, `ethosu_gem.c`, and `ethosu_job.c`.

## Integration Points
- Serves as the ABI between the driver’s probe/reset path, command-stream validator, and scheduler backend.
- The UAPI-facing NPU-info struct cached in `ethosu_device` is exported to userspace from `ethosu_drv.c`.

## Risks
- Register constants and command opcodes are hardware ABI; mistakes here break either MMIO programming or command-stream interpretation.
- The shared device struct includes both runtime-PM and scheduler state, so field semantics must remain stable across subsystems.

## Test/Build Signals
- Build signals: all Ethos-U translation units compile against a single register and struct definition set.
- Runtime signals: correct reset behavior, queue programming, IRQ decoding, and NPU-info reporting.

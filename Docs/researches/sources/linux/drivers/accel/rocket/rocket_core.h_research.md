# Research: sources/linux/drivers/accel/rocket/rocket_core.h

## Purpose
Defines the per-core Rocket hardware state container and the register-access macros shared across the driver.

## Important APIs/Data Structures
`struct rocket_core` contains device linkage, MMIO base pointers, IRQ, clocks, resets, IOMMU group, in-flight job tracking, reset workqueue state, scheduler state, and fence sequence bookkeeping. The `rocket_pc_*`, `rocket_cna_*`, and `rocket_core_*` macros abstract register reads/writes against the three mapped register windows.

## Control Flow
This header itself has no runtime control flow, but it shapes most of the driver: probe fills the struct, job submission reads/writes registers through the macros, and reset/runtime PM paths depend on its members.

## Dependencies
Includes DRM scheduler, clock/reset, MMIO, mutex type, and `rocket_registers.h` definitions for register offsets and field macros.

## Integration Points
Used by `rocket_core.c`, `rocket_device.h`, and `rocket_job.c`. It is the central shared state definition connecting core init, runtime PM, IRQ handling, and job scheduling.

## Risks
The register macros assume the corresponding resource bases are correctly mapped and that the offset normalization relative to `REG_*_S_STATUS` stays consistent with `rocket_registers.h`.

## Test/Build Signals
Build success depends on matching register names with `rocket_registers.h`. Runtime correctness shows up as valid MMIO accesses during version reads, job submission, and interrupt handling.

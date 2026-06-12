# Research: sources/linux/arch/arm/mach-versatile/integrator.c

## Purpose
- Provides the shared Integrator core-module register accessors and reserve logic used by AP and CP variants.
- The main implementation entry points in this file are `cm_get, cm_control, cm_clear_irqs, cm_init, integrator_reserve`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,core-module-integrator`.

## Important APIs/Data Structures
- Key C-visible routines are `cm_get, cm_control, cm_clear_irqs, cm_init, integrator_reserve`.
- Important structures or typed globals include `of_device_id, device_node`.

## Control Flow
- The implementation is organized around `cm_get` and then fans out into `cm_control, cm_clear_irqs, cm_init, integrator_reserve` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `arm,core-module-integrator`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/types.h, linux/kernel.h, linux/init.h, linux/device.h, linux/export.h, linux/spinlock.h, linux/interrupt.h, linux/irq.h, and 15 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `integrator-hardware.h, integrator-cm.h, integrator.h`.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `arm,core-module-integrator`.
- It also shares state or declarations with sibling files through `integrator-hardware.h, integrator-cm.h, integrator.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.

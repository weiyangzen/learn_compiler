# Research: sources/linux/drivers/gpu/drm/panthor/panthor_hw.h

## Purpose
Defines the Panthor hardware abstraction used to hide architecture-specific reset, L2 power, and power-change tracing operations.

## Important APIs and Data Structures
`struct panthor_hw_ops` contains function pointers for soft reset, L2 power off/on, and optional power-change IRQ enable/disable. `struct panthor_hw` wraps the ops table. Public functions initialize hardware info and register/unregister power-status tracing. Inline helpers dispatch through `ptdev->hw->ops`, and `panthor_hw_has_pwr_ctrl()` identifies GPU architectures 14 and newer.

## Control Flow
There is no complex flow in the header. Device and firmware code call inline helpers after `panthor_hw_init()` has selected an ops table. The `has_pwr_ctrl` predicate selects between legacy GPU registers and newer power-controller registers in implementation code.

## Dependencies
Depends on `panthor_device.h` and `panthor_regs.h`. Callers must ensure `ptdev->hw` is initialized before invoking inline operation dispatchers.

## Integration Points
Used by `panthor_device.c`, `panthor_fw.c`, `panthor_gpu.c`, and `panthor_hw.c` itself. It is the contract between common device sequencing and architecture-specific GPU/power-controller implementations.

## Risks
Inline dispatch has no null checks; failed or skipped `panthor_hw_init()` would lead to crashes if callers proceed. New architecture support must provide all required ops used by device/FW paths, especially reset and L2 power.

## Test and Build Signals
Build validates ops signatures. Runtime validation includes successful hardware binding during probe, reset and L2 power operations across supported architecture ranges, and correct v14 power-controller path selection.

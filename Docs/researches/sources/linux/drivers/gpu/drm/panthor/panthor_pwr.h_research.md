# Research: sources/linux/drivers/gpu/drm/panthor/panthor_pwr.h

## Purpose

`panthor_pwr.h` declares the public interface for Panthor PWR_CONTROL management. It is a small subsystem boundary used by device initialization, reset, PM, and GPU power sequencing code.

## Important APIs/Data Structures

The header forward-declares `struct panthor_device` and exposes:

- `panthor_pwr_init()` to initialize optional PWR_CONTROL state and IRQs.
- `panthor_pwr_unplug()` to stop PWR IRQ activity and wake waiters during teardown.
- `panthor_pwr_reset_soft()` to request a hardware soft reset through PWR_CONTROL.
- `panthor_pwr_l2_power_off()` and `panthor_pwr_l2_power_on()` for L2 domain sequencing.
- `panthor_pwr_suspend()` and `panthor_pwr_resume()` for IRQ PM handling.

## Control Flow

Device bring-up calls `panthor_pwr_init()` after hardware feature discovery. Reset code can then prefer `panthor_pwr_reset_soft()` when PWR_CONTROL allows it. GPU power-on paths use `panthor_pwr_l2_power_on()` to bring up L2 and delegate shader/tiler domains; power-down paths use `panthor_pwr_l2_power_off()` to retract delegated domains before L2 shutdown. PM and unplug paths call the suspend/resume/unplug hooks.

## Dependencies

The header has no direct includes beyond its guard. Implementations and callers must provide the full `struct panthor_device` definition through other Panthor headers.

## Integration Points

The interface plugs into Panthor device lifecycle, GPU reset logic, and runtime/system PM. It complements lower-level register definitions in `panthor_regs.h` and feature probing in Panthor hardware helpers.

## Risks

Because the header hides whether PWR_CONTROL exists, callers must tolerate no-op behavior on devices without the block. Reset and power sequencing users must still handle negative errors when hardware denies commands or transitions time out.

## Test/Build Signals

Compile coverage should include callers with this header on all Panthor builds. Runtime signals include successful no-op behavior on hardware without PWR_CONTROL, reset fallback behavior when `panthor_pwr_reset_soft()` returns an error, and PM paths invoking suspend/resume without null-pointer faults.

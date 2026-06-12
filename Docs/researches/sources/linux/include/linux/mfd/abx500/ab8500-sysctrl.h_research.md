# Research: sources/linux/include/linux/mfd/abx500/ab8500-sysctrl.h

## Purpose
This header defines AB8500 system-control register accessors, register addresses, and bit masks for turn-on status, reset, watchdog, low-battery handling, system clocks, RF clock buffers, dithering, SWAT, and AB9540 system clock controls.

## Important APIs and Data Structures
When `CONFIG_AB8500_CORE` is enabled, `ab8500_sysctrl_read()` and `ab8500_sysctrl_write()` are declared as real external APIs. Otherwise, inline stubs return success without touching hardware. `ab8500_sysctrl_set()` and `ab8500_sysctrl_clear()` are convenience wrappers over masked writes.

Register macros use 16-bit addresses such as `AB8500_TURNONSTATUS`, `AB8500_RESETSTATUS`, `AB8500_STW4500CTRL*`, `AB8500_MAINWDOGCTRL`, `AB8500_SYSCLKCTRL`, and AB9540-specific clock buffer registers. Bit macros define individual enable/status bits and mask/shift pairs for fields. Watchdog helper constants `AB8500_ENABLE_WD`, `AB8500_KICK_WD`, and `AB8500_WD_RESTART_ON_EXPIRE` mirror main watchdog control bits.

## Control Flow
Consumers read status registers to determine turn-on, reset, key-press, and clock-request state. For control operations, consumers call `ab8500_sysctrl_set()` or `ab8500_sysctrl_clear()` to update selected bits without rewriting the whole register. The underlying implementation is responsible for mapping the 16-bit sysctrl address into AB8500 register transport.

Configuration-dependent stubs mean control flow differs by build: with AB8500 core disabled, calls compile and return zero but do not perform hardware IO.

## Dependencies
The header depends on Linux bitops for `BIT()`. Real accessor availability depends on `CONFIG_AB8500_CORE`. It assumes consumers understand the AB8500/AB9540 sysctrl address space and use matching chip variants.

## Integration Points
Integration points include power/reset management, watchdog drivers, clock control, low-battery policy, USB/TV/audio clock gating, RF clock buffer configuration, and AB9540-specific SYSCLK12 handling. The generic set/clear helpers are intended for subsystem drivers that need narrow sysctrl changes.

## Risks
The disabled-core stubs returning zero can hide missing hardware support in builds where callers expect real side effects. Many field macros are mask/shift pairs; callers must shift and mask consistently. AB9540-specific registers must not be applied blindly to older AB8500 variants. Watchdog and reset bits can power off or reset hardware, so misuse is high impact.

## Test and Build Signals
Build signals include both `CONFIG_AB8500_CORE=y` and disabled-core configurations compiling cleanly. Runtime signals include correct turn-on/reset-status reads, sysctrl masked writes preserving unrelated bits, watchdog enable/kick behavior, clock request/status changes matching hardware events, and variant-appropriate handling of AB9540-only SYSCLK12 registers.

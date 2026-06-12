# Research: sources/linux/arch/m68k/mac/misc.c

## Purpose
This file collects Macintosh-specific machine services that do not belong to a single controller driver: PRAM access, RTC read/write, poweroff, restart, and the `mach_hwclk` implementation.

## Important APIs/Data Structures
Important public APIs are `mac_pram_read_byte()`, `mac_pram_write_byte()`, `mac_pram_get_size()`, `mac_poweroff()`, `mac_reset()`, and `mac_hwclk()`. Internally it defines transport-specific helpers for CUDA, PMU, and VIA-backed PRAM/RTC access, the `RTC_OFFSET` constant for converting Mac epoch to Unix epoch, and a local `rom_reset` function pointer for ROM jump-based restart.

## Control Flow
The file has three main control paths. First, PRAM access dispatches by `macintosh_config->adb_type`: VIA-backed ADB variants use bit-banged RTC commands over VIA1, CUDA machines use `cuda_request()`, and PMU-backed PowerBooks use `pmu_request()`. Second, poweroff and reset dispatch similarly, selecting OSS, VIA, CUDA, PMU, or direct ROM reset paths. The 68030 reset path temporarily installs a transparent translation, jumps to physical memory, disables the MMU and caches, resets devices, and transfers control to the ROM vector; non-030 systems fall back to a booter/ROM-based jump. Third, `mac_hwclk()` reads or writes hardware time through the appropriate backend and uses the local `unmktime()` helper to convert seconds to `struct rtc_time` when reading.

## Dependencies
Dependencies include CUDA and PMU request APIs, VIA register mappings from `<asm/mac_via.h>`, OSS power control from `<asm/mac_oss.h>`, CPU feature macros, generic RTC/time helpers, and machine classification through `macintosh_config`.

## Integration Points
`config.c` wires `mac_hwclk`, `mac_reset`, and `mac_poweroff` into the machine descriptor. NVRAM users call the PRAM helpers when `CONFIG_NVRAM` is enabled. The file also depends on controller initialization done earlier in `config.c`, especially VIA or OSS mapping and CUDA/PMU discovery.

## Risks
This file contains several hardware-critical paths with model-specific assumptions. The reset logic manipulates MMU state and jumps into ROM, so errors are catastrophic. RTC/PRAM code relies on exact bit-level timing and interrupts being disabled around VIA transactions. CUDA powerdown includes known exceptions where polling forever would hang. Time handling also explicitly notes 2040 wraparound limitations for CUDA/PMU clocks.

## Test/Build Signals
Build signal: successful compilation with different `CONFIG_NVRAM`, `CONFIG_ADB_CUDA`, and `CONFIG_ADB_PMU` combinations. Runtime signals include stable RTC reads, working PRAM persistence, clean shutdown/restart behavior, and correct machine callback behavior under `machdep`.

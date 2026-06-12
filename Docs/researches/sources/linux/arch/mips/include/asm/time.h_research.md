# Research: sources/linux/arch/mips/include/asm/time.h

## Purpose
Declares the MIPS board and CPU timer hooks used to bootstrap clockevent and clocksource support. It provides the small inline dispatchers that connect generic timekeeping to the R4K counter when configured.

## Important APIs/Data Structures
Callable surface: `plat_time_init`, `get_c0_perfcount_int`, `get_c0_compare_int`, `r4k_clockevent_init`, `init_r4k_clocksource`. Key structs: `struct clock_event_device`.

## Control Flow
Control is simple and compile-time gated: `mips_clockevent_init()` and `init_mips_clocksource()` either call R4K-backed initializers or return neutral status when the relevant config option is disabled.

## Dependencies
Direct dependencies: `linux/rtc.h`, `linux/spinlock.h`, `linux/clockchips.h`, `linux/clocksource.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by arch time init code, board bring-up, and generic clockevent/clocksource registration. Depends on `clock_event_device`, `rtc_lock`, and platform-specific timer setup routines.

## Risks
Misconfigured hooks can leave a system booting without a usable tick source. The main hazards are config mismatches and board code failing to provide the promised externs.

## Test/Build Signals
Build behavior depends on `CONFIG_CEVT_R4K`, `CONFIG_CSRC_R4K`. Extern or inline entry points exposed here include `plat_time_init`, `get_c0_perfcount_int`, `get_c0_compare_int`, `r4k_clockevent_init`, `init_r4k_clocksource`.

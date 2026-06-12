# Research: sources/linux/arch/x86/kernel/io_delay.c

## Purpose
Selects and implements the legacy I/O delay strategy used by `inb_p()`/`outb_p()` style accesses on x86. It supports compile-time defaults, command-line overrides, and DMI quirks for hardware that breaks when the traditional port `0x80` delay is used.

## Important APIs/Data Structures
- Global `io_delay_type` holds the active strategy: port `0x80`, port `0xED`, `udelay(2)`, or no delay.
- `native_io_delay()` performs the actual delay and is exported so paravirt or low-level port-I/O code can call a stable native helper.
- `io_delay_init()` applies DMI-based quirks unless the user already overrode the mode.
- `io_delay_param()` parses the early `io_delay=` kernel parameter.
- The `io_delay_0xed_port_dmi_table` identifies known HP/Compaq/Quanta boards that require the alternate port.

## Control Flow
The file starts with a configuration-derived default. Very early boot can replace that default via `io_delay=0x80|0xed|udelay|none`, which also suppresses automatic DMI quirks. Later `io_delay_init()` checks the DMI table and flips the strategy from `0x80` to `0xED` on known-bad systems. Every delayed port-I/O call then reaches `native_io_delay()`, which either emits one of the legacy dummy `outb` instructions, performs a 2-microsecond busy wait, or does nothing.

## Dependencies
Depends on generic delay, DMI, and port-I/O helpers. It is also indirectly tied to paravirt because the comment notes that paravirt expects `native_io_delay()` to remain a constant target.

## Integration Points
This file sits under old-style port-I/O macros and chipset initialization code that still expects explicit bus delay semantics between operations. The early parameter and DMI hooks let platform-specific needs override the generic build default without changing all callers.

## Risks
Too much delay hurts boot speed; too little or the wrong dummy port can lock up quirky hardware. The `udelay` fallback also lacks the side effects of real port I/O and is imprecise during the earliest uncalibrated boot window, so it is only a pragmatic substitute.

## Test/Build Signals
Build signals are the chosen `CONFIG_IO_DELAY_*` default and registration of the early parameter. Runtime signals are `pr_notice` messages for DMI quirks and stable behavior of port-I/O-heavy legacy initialization code on affected machines.

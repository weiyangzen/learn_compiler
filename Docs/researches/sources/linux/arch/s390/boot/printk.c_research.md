# Research: sources/linux/arch/s390/boot/printk.c

## Purpose
This file provides the decompressor logging subsystem. It formats printk-style messages into a local ring buffer, optionally prints them via the SCLP early console with loglevel filtering, and can symbolize addresses using a linker-generated decompressor symbol table.

## Important APIs/Data Structures
The public API is boot_printk plus boot_rb_dump. Important state includes boot_console_loglevel, boot_ignore_loglevel, boot_earlyprintk, bootdebug, bootdebug_filter, the boot_rb ring buffer and boot_rb_off cursor. Important helpers include boot_rb_add, findsym/strsym for %pS symbolization, printk_loglevel, boot_console_earlyprintk, add_timestamp, and the small integer-formatting helpers as_hex, as_dec, and strpad.

## Control Flow
boot_printk prepends a synthetic printk level and optional timestamp, parses a limited format subset, writes the formatted string into the ring buffer, and conditionally emits it to SCLP depending on loglevel and bootdebug settings. boot_rb_dump replays saved entries only when debug output was previously suppressed, giving later failure handlers a way to surface early logs.

## Dependencies
It depends on SCLP early printing, the boot string helpers, the decompressor symbol table section produced by the linker, TOD clock support for timestamps, and low-level boot globals such as bootdebug and logging configuration from ipl_parm.c.

## Integration Points
All boot files use the boot_emerg through boot_debug macros from boot.h, which route here. pgm_check.c and decompressor.c both call boot_rb_dump on fatal paths, and symbolization quality depends on vmlinux.lds.S collecting .decompressor.syms into the linked image.

## Risks
The formatter is intentionally small and only supports a narrow conversion set, so callers must stay within that subset. Because the ring buffer is overwrite-on-wrap and early console output can be filtered, missing logs may reflect configuration rather than absence of events.

## Test/Build Signals
Build signals include successful linkage of _decompressor_syms_start/end. Runtime signals are visible early console output under earlyprintk or high enough loglevel, correct timestamping when enabled, and meaningful %pS names during boot panics or program checks.

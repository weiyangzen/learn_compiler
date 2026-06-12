# Research: sources/linux/include/linux/printk.h

## Purpose
Defines the kernel logging interface: log-level parsing, `printk()`/`pr_*()` wrappers, printk indexing, rate-limited and one-shot logging, stack/log-buffer helpers, and hex-dump helpers.

## Important APIs/Data Structures
Key data includes `console_printk[]`, `struct va_format`, optional `struct pi_entry` for `CONFIG_PRINTK_INDEX`, and dump-prefix enums. Important APIs include `_printk()`, `vprintk_emit()`, `printk_deferred()`, `pr_emerg()` through `pr_debug()`, `printk_once()`, `printk_ratelimited()`, `hex_dump_to_buffer()`, and `print_hex_dump()`.

## Control Flow
`printk_get_level()` recognizes `KERN_SOH_ASCII` headers, while `printk_skip_headers()` strips chained loglevel markers. `printk()` routes through `printk_index_wrap()`, which may emit a static `.printk_index` entry before calling `_printk()`. Debug macros select dynamic debug, DEBUG builds, or `no_printk()` stubs.

## Dependencies
Uses kernel init, linkage, ratelimit, once, dynamic-debug, file-ops, console, IRQ, and stdarg infrastructure.

## Integration Points
This is the common logging surface for drivers, core kernel code, `/dev/kmsg`, panic paths, console replay, and dynamic debug.

## Risks
Logging context matters: deferred printing, NMI/SMP synchronization, rate-limit state, and `CONFIG_PRINTK=n` stubs can change behavior. Format strings must remain valid for `__printf` checking and indexing.

## Test/Build Signals
Build combinations for `CONFIG_PRINTK`, `CONFIG_PRINTK_INDEX`, `CONFIG_DYNAMIC_DEBUG`, `DEBUG`, `CONFIG_SMP`, and `CONFIG_EARLY_PRINTK` are the key signals.

# Research: sources/linux/arch/s390/kernel/early_printk.c

## Purpose
This file registers an SCLP-backed early console so s390 can print diagnostic output before the full console stack is initialized.

## Important APIs/data structures
The console implementation is `sclp_early_console`, whose write callback is `sclp_early_write()`. The public initialization hook is `register_early_console()`, and boot-parameter parsing is handled by `setup_early_printk()` through `early_param("earlyprintk", ...)`.

## Control flow
`setup_early_printk()` runs during early parameter parsing and accepts either plain `earlyprintk` or `earlyprintk=sclp`. It calls `register_early_console()`, which avoids double-registration, checks whether SCLP line mode or VT220 support is available, assigns the global `early_console`, and registers it with the console core. Writes then flow directly to `__sclp_early_printk()`.

## Dependencies
It depends on the console core, early init hooks, `asm/sclp.h`, and the broader early-boot `early_console` mechanism declared through `asm/setup.h`.

## Integration points
This file integrates with early exception reporting in `early.c`, boot-parameter parsing, and the SCLP console transport.

## Risks
The console only works if SCLP capabilities were detected correctly, and it intentionally accepts only the `sclp` backend. Because it runs before the full console stack is ready, any misuse or failed capability check reduces early observability significantly.

## Test/build signals
There are no direct tests. Runtime validation is visible when early boot or early panic messages appear over the SCLP console after passing `earlyprintk`.

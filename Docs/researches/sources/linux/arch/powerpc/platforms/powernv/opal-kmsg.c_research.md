# Research: sources/linux/arch/powerpc/platforms/powernv/opal-kmsg.c

## Purpose
`opal-kmsg.c` registers a panic-time kmsg dumper whose only job is to force the OPAL console to flush buffered output, ensuring panic text reaches the firmware console.

## Important APIs/Data Structures
- `struct kmsg_dumper opal_kmsg_dumper`: single dumper object registered at boot.
- `kmsg_dump_opal_console_flush()`: callback that checks the dump reason and calls `opal_flush_console(0)` only for `KMSG_DUMP_PANIC`.
- `opal_kmsg_init()`: init wrapper around `kmsg_dump_register()`.

## Control Flow
- `opal.c` calls `opal_kmsg_init()` during OPAL subsystem initialization.
- The dumper stays idle for normal dumps.
- On panic, the kernel invokes the dumper callback, which flushes vterm 0 through OPAL.

## Dependencies
- Linux kmsg dump framework.
- OPAL console flush support provided by `opal_flush_console()` in `opal.c`.

## Integration Points
- This file is not a standalone driver; it is a support component invoked by `opal_init()`.
- It complements the normal OPAL event poller by handling the special case where panic stops regular polling.

## Risks
- It assumes console 0 is the relevant OPAL console.
- If firmware lacks working flush behavior, panic output can still be lost.
- Registration failure is only logged, so the system can continue without this safety net.

## Test/Build Signals
- Runtime signal is a successful `kmsg_dump_register()` with no error log.
- Panic-path validation would be empirical: panic output should fully appear on the OPAL console.

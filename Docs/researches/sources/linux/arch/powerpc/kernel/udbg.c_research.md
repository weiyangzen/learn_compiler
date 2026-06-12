# Research: sources/linux/arch/powerpc/kernel/udbg.c

## Purpose
This file implements the generic early debug console framework for PowerPC. It provides shared `udbg_*` function pointers, string/printf helpers, and boot-console registration logic while delegating actual character I/O to platform-specific backends.

## Important APIs/Data Structures
- Global hooks `udbg_putc`, `udbg_flush`, `udbg_getc`, and `udbg_getc_poll` define the active low-level backend.
- `udbg_early_init()` selects one backend based on `CONFIG_PPC_EARLY_DEBUG_*`.
- `udbg_puts()`, `udbg_write()`, and `udbg_printf()` are the reusable printing APIs used by xmon and early fault code.
- `struct console udbg_console` is the boot console registered through `register_early_udbg_console()`.

## Control Flow
During very early boot, `udbg_early_init()` chooses one backend initializer. If early debug is enabled and the backend installed `udbg_putc`, the file raises console loglevel and registers a boot console. Later printing paths funnel through `udbg_write()`/`udbg_puts()`, which emit characters one by one and optionally flush at the end.

## Dependencies
- Core console layer (`register_console`, `early_console`, `console_loglevel`).
- Platform-specific backend initializers declared in `asm/udbg.h`.
- Standard formatting via `vsnprintf`.

## Integration Points
- Used by early exception paths, firmware/debugger code, and any early boot logic that needs output before the normal console stack is ready.
- Serves as the backend-selection layer above files like `udbg_16550.c`.

## Risks
- Only one early-debug backend is expected; misconfiguration can make the kernel effectively non-bootable on other hardware, as the file warns.
- Because it runs very early, it cannot rely on the normal driver model or late console initialization guarantees.

## Test/Build Signals
- Gated by many `CONFIG_PPC_EARLY_DEBUG_*` options and `CONFIG_PPC_EARLY_DEBUG`.
- Observable validation is boot-time logging on the expected platform and successful early-console registration.

# Research: sources/linux/arch/mips/pic32/pic32mzda/Makefile

## Purpose
This Makefile selects the PIC32MZDA platform objects that implement configuration, early clocking, board initialization, and timer setup, with optional early-console support.

## Important APIs/data structures
- Core object list: `config.o early_clk.o init.o time.o`
- Conditional early-printk additions: `early_console.o` and `early_pin.o`

## Control flow
At build time, the always-on PIC32MZDA objects are compiled whenever the platform is selected. If `CONFIG_EARLY_PRINTK` is enabled, the early UART and pin-mux helpers are also built.

## Dependencies
- `CONFIG_PIC32MZDA` through parent Makefile inclusion.
- `CONFIG_EARLY_PRINTK` for optional early-console sources.

## Integration points
- Encodes the split between mandatory platform bring-up and optional early debug output.
- Mirrors the runtime dependency in `init.c`, which only calls `fw_init_early_console()` when early printk is configured.

## Risks
- If early console code changes symbol names without updating the Makefile, early debug support disappears at build time.

## Test/build signals
- Presence or absence of `early_console.o` and `early_pin.o` in the build output directly reflects `CONFIG_EARLY_PRINTK`.

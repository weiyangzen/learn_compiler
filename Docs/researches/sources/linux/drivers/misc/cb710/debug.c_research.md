# Research: sources/linux/drivers/misc/cb710/debug.c

## Purpose
This optional file implements CB710 register-dump debugging support. It reads selected blocks of device registers at 8-, 16-, or 32-bit widths and prints formatted debug output.

## Important APIs/data structures
The exported API is `cb710_dump_regs(struct cb710_chip *chip, unsigned select)`. Local static data includes `allow[]`, which marks readable register positions, `prefix[]`, which labels register blocks, and generated helper functions from the `CB710_*_TEMPLATE` macros.

## Control flow
`cb710_dump_regs()` normalizes the caller's selection: if no register block is selected it dumps all, and if no access width is selected it defaults to 8-bit access. It then invokes the generated read-and-dump functions for requested 32-bit, 16-bit, and 8-bit accesses.

Each generated reader skips disallowed register offsets, performs `ioread8/16/32()` from `chip->iobase`, and the dumper emits formatted `dev_dbg()` lines with `x` placeholders for unreadable fields.

## Dependencies
The file depends on `linux/cb710.h`, kernel formatting helpers, module exports, and the `DEBUG` build flag controlled by `CONFIG_CB710_DEBUG` in the Makefile. It reads MMIO through `chip->iobase`.

## Integration points
It is linked into `cb710.o` only when `CONFIG_CB710_DEBUG` is enabled. Other CB710-related code can call the exported `cb710_dump_regs()` helper for diagnostics.

## Risks
Register dumps can have side effects on hardware if disallowed registers are accidentally marked readable. The `allow[]` table is therefore part of the safety contract. Large debug output can obscure other dmesg signals and should remain developer-focused.

## Test/build signals
Build signal is conditional inclusion of `debug.o` under `CONFIG_CB710_DEBUG`. Runtime signal is `dev_dbg()` output showing labeled MMC/MS/SM register blocks when `cb710_dump_regs()` is called with debug logging enabled.

# Research: sources/linux/arch/arm/mach-omap1/serial.h

## Purpose
Declares OMAP serial configuration constants shared by early debug, decompression, and platform serial setup code.

## Important APIs/data structures
- `OMAP_UART_INFO_OFS`: RAM scratch offset used by early debug code to communicate UART selection.
- Port-shift constants `OMAP_PORT_SHIFT` and `OMAP7XX_PORT_SHIFT`.
- Base baud constants `OMAP1510_BASE_BAUD` and `OMAP16XX_BASE_BAUD`.
- Debug LL UART encoding constants `OMAP1UART1`, `OMAP1UART2`, `OMAP1UART3`.
- `omap_serial_init()` declaration.

## Control flow
There is no runtime control flow in the header. It defines the constants that other boot/debug code reads to configure low-level UART access before the regular serial driver stack is alive.

## Dependencies
Only depends on basic kernel init declarations. Comments tie it to `uncompress.h` and debug assembly macros, even though those files are outside this subset.

## Integration points
Used by `serial.c` and by early boot/debug code paths that need consistent UART numbering and baud assumptions. The scratch offset contract integrates with decompressor and debug-LL flows.

## Risks
The header documents fragile assumptions: the decompressor must not overwrite `OMAP_UART_INFO_OFS`, and debug code must read it before paging changes. Any mismatch between early boot users and these constants will break early serial diagnostics.

## Test/build signals
Build impact is straightforward because consumers compile against these macros. Runtime validation is indirect through working early boot debug output and correct UART selection during decompression/debug-LL stages.

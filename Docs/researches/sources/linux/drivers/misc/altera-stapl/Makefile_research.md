# Research: sources/linux/drivers/misc/altera-stapl/Makefile

## Purpose
Builds the Altera STAPL driver as a composite kernel object.

## Important APIs/Data Structures
`altera-stapl-y` contains the mandatory objects: `altera-jtag.o`, `altera-comp.o`, and `altera.o`. `altera-stapl-$(CONFIG_HAS_IOPORT)` conditionally adds `altera-lpt.o`. `obj-$(CONFIG_ALTERA_STAPL)` links the composite object into the kernel or module.

## Control Flow
There is no runtime flow. Build-time selection determines whether bytecode interpretation, decompression, JTAG helpers, and optional parallel-port JTAG support are linked.

## Dependencies
Depends on `CONFIG_ALTERA_STAPL` from Kconfig and optionally `CONFIG_HAS_IOPORT` for direct I/O port support.

## Integration Points
The linked object exports `altera_init()` and internal helper symbols across its object files. When `CONFIG_HAS_IOPORT` is disabled, callers must provide a `jtag_io` callback because the default LPT fallback is absent.

## Risks
The conditional LPT object changes runtime fallback behavior. A build without I/O port support can still compile, but `altera_init()` fails with `-ENODEV` if no callback is provided.

## Test/Build Signals
Build checks should cover `CONFIG_ALTERA_STAPL=m` with and without `CONFIG_HAS_IOPORT`. Link errors would indicate missing declarations between `altera.c`, `altera-comp.c`, `altera-jtag.c`, and `altera-lpt.c`.

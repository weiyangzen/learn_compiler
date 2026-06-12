# Research: sources/linux/drivers/misc/altera-stapl/altera-exprt.h

## Purpose
Declares cross-object helper functions for the Altera STAPL composite driver.

## Important APIs/Data Structures
Declares `altera_shrink()` for decompression and `netup_jtag_io_lpt()` for optional ByteBlaster-style parallel-port JTAG I/O. It contains no structures.

## Control Flow
This file has no runtime control flow. It enables `altera.c` to call the decompressor and optional LPT transport without directly owning those definitions.

## Dependencies
Depends on Linux integer typedefs available through including translation units. `netup_jtag_io_lpt()` is only linked when `CONFIG_HAS_IOPORT` adds `altera-lpt.o`.

## Integration Points
`altera.c` includes this header for `altera_shrink()` and for the default JTAG callback fallback. `altera-comp.c` and `altera-lpt.c` include it to provide matching definitions.

## Risks
The header does not wrap the LPT prototype in `CONFIG_HAS_IOPORT`, so build correctness relies on call sites checking configuration before using the fallback in builds that omit `altera-lpt.o`.

## Test/Build Signals
Successful builds with and without `CONFIG_HAS_IOPORT` verify that the prototype/linkage split remains correct. Runtime fallback to LPT should only be expected in I/O-port-capable builds.

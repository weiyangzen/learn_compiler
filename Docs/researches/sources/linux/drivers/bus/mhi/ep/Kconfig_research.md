# Research: sources/linux/drivers/bus/mhi/ep/Kconfig

## Purpose
Defines the kernel configuration symbol for building the MHI endpoint bus stack.

## Important APIs/data structures
- `config MHI_BUS_EP`
- Help text describing MHI endpoint usage for modem-class devices.

## Control flow
- When enabled, this symbol allows Kbuild to compile the endpoint implementation under `drivers/bus/mhi/ep/`.

## Dependencies
- Kconfig infrastructure.
- The endpoint Makefile and source files selected by this symbol.

## Integration points
- Feeds `drivers/bus/mhi/Makefile` and `drivers/bus/mhi/ep/Makefile`.

## Risks
- Low; most issues would be documentation drift in the help text or symbol-name mismatches with Makefiles.

## Test/build signals
- Build signal is successful selection of endpoint MHI objects when `CONFIG_MHI_BUS_EP` is set.
- No runtime behavior exists in this file.

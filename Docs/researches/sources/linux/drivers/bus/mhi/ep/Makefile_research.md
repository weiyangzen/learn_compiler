# Research: sources/linux/drivers/bus/mhi/ep/Makefile

## Purpose
Defines the object list used to build the MHI endpoint stack.

## Important APIs/data structures
- `obj-$(CONFIG_MHI_BUS_EP) += mhi_ep.o`
- `mhi_ep-y := main.o mmio.o ring.o sm.o`

## Control flow
- If `CONFIG_MHI_BUS_EP` is enabled, Kbuild links `main.o`, `mmio.o`, `ring.o`, and `sm.o` into the composite endpoint object `mhi_ep.o`.

## Dependencies
- Kbuild object-aggregation semantics.
- The endpoint source files named in `mhi_ep-y`.

## Integration points
- Couples the endpoint Kconfig symbol to the concrete implementation split across the four endpoint source files.

## Risks
- Missing or stale object names would silently omit parts of the endpoint stack from the build.

## Test/build signals
- Build signal is successful linkage of the combined endpoint object under the selected config.
- No runtime behavior exists in this file.

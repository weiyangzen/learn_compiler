# Research: sources/linux/drivers/net/can/ctucanfd/Makefile

## Purpose
The CTU CAN FD Makefile maps Kconfig symbols to module objects. It builds the shared base implementation and optional bus-specific drivers.

## Important APIs/data structures
- `obj-$(CONFIG_CAN_CTUCANFD) := ctucanfd.o` creates the common module.
- `ctucanfd-y := ctucanfd_base.o` makes the base object the content of `ctucanfd.o`.
- `CONFIG_CAN_CTUCANFD_PCI` and `CONFIG_CAN_CTUCANFD_PLATFORM` add separate PCI and platform objects.

## Control flow
There is no runtime flow. Build flow composes `ctucanfd.o` from `ctucanfd_base.o`, then optionally builds wrappers that call exported common functions.

## Dependencies
- Depends on Kconfig symbols from `ctucanfd/Kconfig`.
- The wrapper objects depend on exported symbols from the base object, notably `ctucan_probe_common()`, `ctucan_suspend()`, and `ctucan_resume()`.

## Integration points
- Kernel build system uses this file to decide module boundaries.
- PCI and platform drivers are separate modules/objects rather than linked into the common module.

## Risks
- If the common symbol is not selected when wrappers are built, link failures would occur; Kconfig `select CAN_CTUCANFD` prevents that.
- Module split requires exported symbols to remain stable between base and wrapper objects.

## Test/build signals
- A successful build produces `ctucanfd.o` when the common option is enabled and additional bus objects when their symbols are selected.

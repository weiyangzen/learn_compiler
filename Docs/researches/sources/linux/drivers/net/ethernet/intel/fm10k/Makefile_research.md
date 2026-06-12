# Research: sources/linux/drivers/net/ethernet/intel/fm10k/Makefile

## Purpose
The fm10k Makefile defines how the Intel Ethernet Switch Host Interface driver is built as a kernel object. It selects the base object composition for `CONFIG_FM10K` and conditionally adds debugfs and DCB support objects.

## Important APIs and Data Structures
- `obj-$(CONFIG_FM10K) += fm10k.o` registers the driver object with Kbuild.
- `fm10k-y` lists required compilation units: main, common hardware, PCI, netdev, ethtool, PF, VF, mailbox, SR-IOV, and TLV modules.
- `fm10k-$(CONFIG_DEBUG_FS)` conditionally adds `fm10k_debugfs.o`.
- `fm10k-$(CONFIG_DCB)` conditionally adds `fm10k_dcbnl.o`.

## Control Flow
Kbuild expands the object list based on configuration. When `CONFIG_FM10K` is disabled, none of these objects are built. When enabled, the common object set is linked into `fm10k.o`; debugfs and DCB objects are included only when their kernel config options are enabled.

## Dependencies
- Depends on the Linux Kbuild system and config symbols `CONFIG_FM10K`, `CONFIG_DEBUG_FS`, and `CONFIG_DCB`.
- The object list must match source files and exported symbols declared in `fm10k.h`.

## Integration Points
- Controls whether `fm10k_debugfs.c` and `fm10k_dcbnl.c` implementations are linked behind the inline stubs declared in `fm10k.h`.
- Links the SR-IOV, mailbox, PF/VF, PCI, netdev, and ethtool implementation files into one driver module or built-in object.

## Risks
- Removing a required object can produce unresolved symbols or missing runtime functionality.
- Adding optional objects unconditionally can break builds when the relevant kernel subsystem is disabled.
- The object order is usually not semantically important for C symbol resolution, but missing dependencies in this list are fatal at link time.

## Test and Build Signals
- Build with `CONFIG_FM10K=m` or built-in to verify the base object list.
- Build matrix should include `CONFIG_DEBUG_FS` and `CONFIG_DCB` enabled and disabled to verify optional stubs and implementations match.

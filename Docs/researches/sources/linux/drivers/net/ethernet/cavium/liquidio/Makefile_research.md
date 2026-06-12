# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/Makefile

## Purpose
This Makefile composes the Cavium LiquidIO driver objects into a shared core object plus PF and VF module front ends.

## Important APIs/Data Structures
- `obj-$(CONFIG_LIQUIDIO_CORE) += liquidio-core.o` builds shared LiquidIO code.
- `liquidio-core-y` includes ethtool, core, request/response manager, Octeon device, CN66XX/CN68XX/CN23XX PF/VF device support, mailbox, memory ops, DROQ, and NIC code.
- `obj-$(CONFIG_LIQUIDIO) += liquidio.o` builds the PF module from `lio_main.o`, `octeon_console.o`, and `lio_vf_rep.o`.
- `obj-$(CONFIG_LIQUIDIO_VF) += liquidio_vf.o` builds the VF module from `lio_vf_main.o`.

## Control Flow
There is no runtime control flow. The file determines which LiquidIO compilation units are linked for core, PF, and VF configurations.

## Dependencies
- The object lists are driven by `CONFIG_LIQUIDIO_CORE`, `CONFIG_LIQUIDIO`, and `CONFIG_LIQUIDIO_VF`.
- Kconfig selects `LIQUIDIO_CORE` from both PF and VF drivers, so shared chip support is compiled for both module families.

## Integration Points
- PF and VF modules share `liquidio-core.o`, including both PF and VF CN23XX setup code and older CN6XXX setup code.
- The chip-specific files in this work item are included through `liquidio-core-y`, not directly by the PF/VF module object lists.

## Risks
- Shared core object composition means PF-only and VF-only builds still compile common chip files; conditional code inside sources must not assume the opposite module is present.
- Missing an object from `liquidio-core-y` can break device setup indirectly through function-pointer tables populated in chip-specific files.

## Test/Build Signals
- Build `CONFIG_LIQUIDIO=m` and `CONFIG_LIQUIDIO_VF=m` independently and together to confirm shared-core linkage.
- Link signals include successful resolution of exported chip setup functions, mailbox helpers, request/response managers, and Octeon device entry points.

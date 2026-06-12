# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/Makefile

## Purpose
This Makefile defines the Quantenna qtnfmac common module and the PCIe transport module composition.

## Important APIs/Data Structures
`ccflags-y` adds the qtnfmac include path. `qtnfmac-objs` includes common objects: `core.o`, `commands.o`, `trans.o`, `cfg80211.o`, `event.o`, `util.o`, and `qlink_util.o`. `qtnfmac_pcie-objs` includes shared-memory IPC and PCIe-specific files. Debug support adds `debug.o` to the PCIe module when `CONFIG_DEBUG_FS` is set.

## Control Flow
Kbuild links the common core as `qtnfmac.o` for `CONFIG_QTNFMAC` and the PCIe transport as `qtnfmac_pcie.o` for `CONFIG_QTNFMAC_PCIE`. Module builds produce separate loadable modules.

## Dependencies
It depends on Kconfig symbols from `qtnfmac/Kconfig` and on source files in both the qtnfmac root and `pcie/` subdirectory. The include flag supports local header includes across those files.

## Integration Points
The common core contains cfg80211 and firmware command logic; PCIe objects provide the concrete `qtnf_bus_ops` implementation consumed through `bus.h`. The parent Quantenna Makefile enters this directory when `CONFIG_QTNFMAC` is enabled.

## Risks
Object list omissions cause unresolved symbols across common/transport boundaries. Debug object inclusion only in the PCIe module means debugfs-related symbols must remain transport-scoped. Adding another transport requires separate object lists while preserving common qtnfmac linkage.

## Test/Build Signals
With PCIe support enabled, the build should link common and PCIe modules cleanly. `CONFIG_DEBUG_FS=y` should include `debug.o` only in `qtnfmac_pcie.o`.

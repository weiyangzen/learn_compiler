# Research: sources/linux/drivers/net/ethernet/marvell/Kconfig

## Purpose
This Kconfig file defines the Marvell Ethernet vendor menu and the selectable Marvell network drivers beneath it. It covers older MV643XX/Orion style MACs, Marvell MDIO, Armada mvneta/mvpp2 families, PXA168, Yukon PCI drivers, debug options, buffer-manager support, PTP support, and nested Octeon/Prestera submenus.

## Important APIs/Data Structures
- `config NET_VENDOR_MARVELL` is the vendor gate and depends on relevant bus/platform coverage or `COMPILE_TEST`.
- Driver symbols include `MV643XX_ETH`, `MVMDIO`, `MVNETA_BM_ENABLE`, `MVNETA`, `MVNETA_BM`, `MVPP2`, `MVPP2_PTP`, `PXA168_ETH`, `SKGE`, `SKGE_DEBUG`, `SKGE_GENESIS`, `SKY2`, and `SKY2_DEBUG`.
- `source` statements include Kconfig files for `octeontx2`, `octeon_ep`, `octeon_ep_vf`, and `prestera`.

## Control Flow
Kconfig exposes `NET_VENDOR_MARVELL` first. When enabled, each driver symbol becomes visible subject to its dependencies. Some options select support libraries automatically, such as `PHYLIB`, `PHYLINK`, `PAGE_POOL`, `PAGE_POOL_STATS`, `MVMDIO`, `HWBM`, `GENERIC_ALLOCATOR`, and `CRC32`. Hidden/helper symbols such as `MVNETA_BM` derive defaults from the visible buffer-manager option and the `MVNETA` build mode.

## Dependencies
- Platform and bus symbols: `PCI`, `CPU_PXA168`, `PPC32`, `PLAT_ORION`, `ARCH_MVEBU`, `ARCH_BERLIN`, `INET`, `HAS_IOMEM`, and `COMPILE_TEST`.
- Networking helper stacks: PHYLIB, PHYLINK, PAGE_POOL, HWBM, GENERIC_ALLOCATOR, CRC32, and optional PTP clock support.
- Nested Marvell driver directories provide their own Kconfig definitions via `source`.

## Integration Points
- The local Makefile consumes the symbols in this file to build Marvell driver objects and subdirectories.
- Parent Ethernet Kconfig includes this file as the Marvell vendor subtree.
- `MVMDIO` is shared by MV643XX and MVNETA/MVPP2 families.
- Debug symbols expose debugfs state dumps for `skge` and `sky2` when the base driver and `DEBUG_FS` are enabled.

## Risks
- Dependency changes can unintentionally expose drivers on unsupported architectures or hide useful `COMPILE_TEST` coverage.
- `MVNETA_BM` has nontrivial built-in/module constraints because it must not be modular when `MVNETA=y`.
- PTP support for `MVPP2_PTP` depends on matching built-in/module states between `PTP_1588_CLOCK` and `MVPP2`.
- Nested `source` paths must stay synchronized with directory layout and the local Makefile.

## Test/Build Signals
- `make menuconfig` should show Marvell drivers only when `NET_VENDOR_MARVELL` is enabled and dependencies are satisfied.
- Build matrix coverage should include built-in and module combinations for `MVNETA`, `MVNETA_BM_ENABLE`, `MVPP2`, `MVPP2_PTP`, `SKGE`, and `SKY2`.
- `COMPILE_TEST` configurations should validate cross-architecture compile visibility without requiring target hardware.

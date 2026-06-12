# Research: sources/linux/drivers/net/dsa/b53/Kconfig

## Purpose
This Kconfig file declares the Broadcom BCM53xx/B53 managed switch driver family and its selectable register-access backends. It lets users enable the common B53 DSA switch library and choose SPI, MDIO, memory-mapped, SRAB, and optional SerDes support.

## Important APIs/data structures
The primary symbol is `B53`, a `menuconfig` depending on `NET_DSA`. It selects several DSA tag protocols: none, Broadcom, legacy Broadcom, legacy FCS, and prepended Broadcom. Bus symbols are `B53_SPI_DRIVER`, `B53_MDIO_DRIVER`, `B53_MMAP_DRIVER`, and `B53_SRAB_DRIVER`. `B53_SERDES` controls optional Northstar Plus SerDes/SGMII PCS code.

## Control flow
When `B53` is enabled, the menu exposes bus-specific drivers according to their dependencies. SPI requires `SPI`; MMAP and SRAB require `HAS_IOMEM`; SRAB also allows either state of `B53_SERDES` through `depends on B53_SERDES || !B53_SERDES` so it can compile with optional SerDes hooks. Defaults enable MMAP on `BCM63XX || BMIPS_GENERIC`, SRAB on `ARCH_BCM_IPROC`, and SerDes on `ARCH_BCM_NSP`.

## Dependencies
This file depends on `NET_DSA`, bus subsystems, MMIO availability, architecture symbols, and DSA tag protocol implementations. It is paired with the local Makefile, where each symbol controls the corresponding object file.

## Integration points
The common B53 library (`b53_common.o`) is built whenever `B53` is selected. Access drivers call into the common library through `b53_switch_alloc`, `b53_switch_register`, `b53_switch_remove`, and `b53_switch_shutdown`; this Kconfig file determines which of those access paths are available.

## Risks
Because `B53` selects multiple tag protocols, enabling the common symbol has broader build effects than a single object. If bus dependencies are too weak, access drivers may compile without required APIs. If defaults are wrong for an architecture, expected platform switches may not appear in a default config.

## Test/build signals
Build signals are config combinations: `B53=y/m` alone should build `b53_common.o`; selecting each backend should add only its object; selecting `B53_SERDES` should build `b53_serdes.o` and allow SRAB to wire PCS operations.

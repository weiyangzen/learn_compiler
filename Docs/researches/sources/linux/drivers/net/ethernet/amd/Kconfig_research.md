# Research: sources/linux/drivers/net/ethernet/amd/Kconfig

## Purpose
`Kconfig` defines configuration options for AMD-family Ethernet drivers in this subtree. It controls menu visibility, per-driver build enablement, architecture/bus dependencies, selected helper libraries, and module names shown to kernel builders.

## Important APIs/data structures
`config NET_VENDOR_AMD` is the vendor menu gate and defaults to enabled when relevant bus/platform dependencies exist. Driver options include legacy LANCE variants (`A2065`, `ARIADNE`, `ATARILANCE`, `DECLANCE`, `HPLANCE`, `MVME147_NET`, `SUN3LANCE`, `SUNLANCE`), PCI drivers (`AMD8111_ETH`, `PCNET32`), MIPS Alchemy Ethernet, AMD XGBE and its DCB/ECC options, and AMD/Pensando `PDS_CORE`.

Options use `tristate` or `bool`, with `depends on`, `select`, and `imply` clauses for platform support and shared libraries such as CRC32, MII, PHYLIB, PTP clock optional support, auxiliary bus, devlink, and net selftests.

## Control flow
Kconfig has declarative configuration flow. If `NET_VENDOR_AMD` is disabled, the nested AMD driver choices are hidden. If enabled, each driver option is available only when its dependency expression is satisfied. Selected symbols force required helper code into the build.

## Dependencies
The file depends on kernel Kconfig symbols for buses and platforms such as PCI, ZORRO, SBUS, DIO, ATARI, MACH_DECSTATION, MVME147, SUN3/SUN3X, ISA/EISA/PCMCIA, ARM64, X86, MIPS_ALCHEMY, ACPI/OF, HAS_IOMEM, HAS_IOPORT, and feature symbols such as DCB and PTP_1588_CLOCK_OPTIONAL.

## Integration points
The AMD Makefile consumes these config symbols to include objects and subdirectories. `HPLANCE` and `MVME147_NET` both cause `7990.o` to be built with their platform-specific objects. User-facing help text documents module names such as `a2065`, `amd8111e`, `pcnet32`, `sunlance`, `amd-xgbe`, and `pds_core`.

## Risks
Incorrect dependencies can expose drivers on unsupported architectures or hide them from valid platforms. Missing `select CRC32`, `MII`, `PHYLIB`, `NET_DEVLINK`, or similar helper dependencies can cause link/build failures. Broad vendor-menu dependencies affect whether all nested AMD drivers are visible, so adding a new platform may require updating `NET_VENDOR_AMD`.

## Test/build signals
Build signals include `oldconfig/menuconfig` visibility for expected platforms and successful `allyesconfig`, `allmodconfig`, and platform-specific builds. For this work item, the key signal is that enabling `HPLANCE` or `MVME147_NET` also builds the shared `7990.o` dependency through the Makefile.

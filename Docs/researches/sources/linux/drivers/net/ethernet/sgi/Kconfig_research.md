# Research: sources/linux/drivers/net/ethernet/sgi/Kconfig

## Purpose
This Kconfig file exposes SGI Ethernet driver configuration options. It gates the vendor submenu and selects dependencies for the IOC3 and O2 MACE Ethernet drivers.

## Important APIs/Data Structures
The key symbols are `NET_VENDOR_SGI`, `SGI_IOC3_ETH`, and `SGI_O2MACE_ETH`. `SGI_IOC3_ETH` is a bool depending on `PCI && SGI_MFD_IOC3` and selects `CRC16`, `CRC32`, and `MII`. `SGI_O2MACE_ETH` is tristate and depends on `SGI_IP32=y`.

## Control Flow
The file first defines the vendor gate. If `NET_VENDOR_SGI` is enabled, users can select the specific SGI IOC3 or O2 MACE drivers. The vendor gate itself depends on either PCI IOC3 MFD support or SGI IP32 platform support.

## Dependencies
Configuration dependencies are architecture/platform-oriented: IOC3 requires PCI plus the SGI IOC3 MFD, while O2 MACE requires the SGI IP32 platform. Selected libraries provide CRC and MII helpers used by the C drivers.

## Integration Points
The symbols feed the SGI Makefile, which builds `ioc3-eth.o` and/or `meth.o`. They also shape whether platform and architecture-specific headers referenced by the drivers are available.

## Risks
`SGI_IOC3_ETH` is bool rather than tristate, so it is built into the kernel when enabled. `SGI_O2MACE_ETH` depends on `SGI_IP32=y`, limiting module usage to kernels built for that platform.

## Test/Build Signals
Build signals include menu visibility under the vendor gate and successful dependency selection for CRC/MII helpers. Configuration tests should cover vendor disabled, IOC3 enabled, O2 MACE enabled, and unavailable options on non-SGI/non-PCI configurations.

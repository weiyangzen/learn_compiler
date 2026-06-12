# Research: sources/linux/drivers/message/fusion/Kconfig

## Purpose
This Kconfig file defines the Fusion Message Passing Technology (MPT) driver family and its transport/control feature selections. The top-level `FUSION` menu enables visibility, while transport-specific symbols select SPI, Fibre Channel, SAS, ioctl control, LAN-over-FC, and logging support.

## Important APIs and Data Structures
- `menuconfig FUSION`: boolean menu gated by `PCI && HAS_IOPORT`; it does not build code by itself.
- `FUSION_SPI`: tristate parallel SCSI host support; depends on `PCI && SCSI` and selects `SCSI_SPI_ATTRS`.
- `FUSION_FC`: tristate Fibre Channel host support; depends on `PCI && SCSI` and `SCSI_FC_ATTRS`.
- `FUSION_SAS`: tristate SAS host support; depends on `PCI && SCSI` and selects `SCSI_SAS_ATTRS`.
- `FUSION_MAX_SGE`: integer range 16 to 128, default 128, controlling maximum scatter-gather entries.
- `FUSION_CTL`: tristate misc ioctl control driver, dependent on at least one storage transport.
- `FUSION_LAN`: tristate LAN over Fibre Channel support, dependent on `FUSION_FC && NET_FC`.
- `FUSION_LOGGING`: boolean dynamic logging facility.

## Control Flow
The `if FUSION` block hides all transport options unless the top menu is enabled. Individual tristate options then drive object selection in the Fusion Makefile. Dependency and select clauses ensure required SCSI attribute frameworks are present for chosen transports.

## Dependencies
- Global dependency: PCI and I/O port support for the menu.
- Storage transports depend on SCSI infrastructure and transport-specific SCSI attribute support.
- The ioctl control driver depends on at least one of SPI, FC, or SAS.
- LAN support depends on Fibre Channel Fusion transport and `NET_FC`.

## Integration Points
- Consumed by `sources/linux/drivers/message/Makefile` through `CONFIG_FUSION`.
- Consumed by `sources/linux/drivers/message/fusion/Makefile` for object composition.
- `FUSION_MAX_SGE` influences runtime driver limits in the Fusion source files outside this work item.
- `FUSION_LOGGING` enables debug-level plumbing referenced in Fusion debug headers.

## Risks
- `FUSION` alone builds no code; users may enable the menu and still get no transport driver.
- `select` usage for SCSI attribute helpers can alter configuration beyond the explicit user choice.
- `FUSION_MAX_SGE` values below the default reduce memory use but can affect I/O segmentation and performance.
- `FUSION_CTL` exposes firmware/control ioctl functionality and should be enabled only when needed.

## Test and Build Signals
- Configuration tests should verify option visibility with and without `PCI`, `HAS_IOPORT`, `SCSI`, and transport attributes.
- Build tests should confirm enabling SPI, FC, SAS, CTL, or LAN produces the objects listed in the Fusion Makefile.
- Runtime validation belongs to the selected transport modules, with logging controlled by `FUSION_LOGGING`.

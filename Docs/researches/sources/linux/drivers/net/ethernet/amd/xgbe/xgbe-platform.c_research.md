# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-platform.c

## Purpose
This file is the platform/ACPI/Device Tree bus binding for first-generation XGBE devices. It discovers MMIO resources, PHY resources, clocks, MAC address, PHY mode, DMA coherency, IRQs, version data, and registers the common netdev.

## Important APIs and Data Structures
- `xgbe_platform_probe()` is the main platform probe path.
- `xgbe_acpi_support()` reads ACPI clock frequency properties.
- `xgbe_of_support()` obtains DMA and PTP clocks from Device Tree clock providers.
- `xgbe_of_get_phy_pdev()` and `xgbe_get_phy_pdev()` handle old split-resource and new grouped-resource PHY layouts.
- `xgbe_v1` selects PHY v1 callbacks and v1 FIFO/timestamp settings.
- ACPI ID `AMDI8001` and OF compatible `amd,xgbe-seattle-v1a` bind to this driver.

## Control Flow
Probe allocates `pdata`, records platform/ACPI state, obtains version data, locates the PHY platform device, determines resource numbering for old versus grouped layouts, maps XGMAC, XPCS, RXTX, SIR0, and SIR1 regions, reads MAC address and validates `phy-mode = xgmii`, checks per-channel IRQ support, reads clock data from ACPI or OF, determines DMA coherency attributes, sets FIFO limits, calls `xgbe_set_counts()`, obtains device/channel/AN IRQs, and invokes `xgbe_config_netdev()`.

Remove deconfigures the common netdev, drops the PHY platform-device reference, and frees private data. Suspend powers down the running netdev and sets PCS low-power mode; resume clears low-power mode, powers the netdev back up, and schedules restart work if the interface is running.

## Dependencies
The file depends on Linux platform, OF, ACPI, clock, property, netdevice, DMA attribute, and resource APIs. It relies on common XGBE allocation/configuration helpers and v1 PHY implementation resources. The platform data contract requires MAC address, `phy-mode`, clocks or ACPI frequency properties, and the correct resource ordering.

## Integration Points
- Registered by `xgbe_platform_init()` from `xgbe-main.c`.
- Selects `xgbe_init_function_ptrs_phy_v1()` through `xgbe_v1`.
- Provides v1 PHY register mappings consumed by `xgbe-phy-v1.c`.
- Supplies common netdev setup with IRQs and DMA attributes consumed by the core driver.

## Risks
Resource numbering differs between old split DT and grouped DT/ACPI layouts; an incorrect count can map the wrong PHY registers. `phy-mode` is strictly required to be XGMII. Per-channel IRQ count assignment uses the maximum channel IRQ array when the property is present, so resource availability must be accurate. Clock rates feed DMA/PTP timing and timestamp addend calculation, making firmware property errors visible as timing drift or broken DMA.

## Test and Build Signals
Build signals include OF/ACPI conditional paths compiling in enabled and disabled configurations. Runtime signals include probe through ACPI and OF, old and new PHY resource layouts, clock acquisition, valid MAC and XGMII property parsing, per-channel IRQ operation, v1 PHY link bring-up, suspend/resume recovery, and clean platform driver unload.

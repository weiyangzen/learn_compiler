# Research: sources/linux/drivers/net/wireless/silabs/Kconfig

## Purpose
This Kconfig file introduces the Silicon Laboratories wireless vendor menu and includes the WFX driver configuration.

## Important APIs/Data Structures
The only symbol defined here is `WLAN_VENDOR_SILABS`, a boolean vendor gate defaulting to `y`. The file conditionally sources `drivers/net/wireless/silabs/wfx/Kconfig` when the vendor gate is enabled.

## Control Flow
Kconfig evaluation presents the vendor option, skips all Silabs-specific driver prompts when disabled, and enters the WFX driver prompt when enabled.

## Dependencies
It depends on the kernel Kconfig system and the relative WFX Kconfig path.

## Integration Points
This file is reached from the wireless driver Kconfig hierarchy and controls visibility of the `CONFIG_WFX` option without directly building code.

## Risks
If the `source` path changes or the vendor symbol is disabled unexpectedly, WFX becomes invisible in configuration even though source files remain present. The vendor symbol does not affect runtime behavior by itself.

## Test/Build Signals
Signals include `make menuconfig` showing "Silicon Laboratories devices", `CONFIG_WFX` visibility under the vendor gate, and generated `.config` values matching the intended build.

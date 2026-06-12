# Research: sources/linux/drivers/nvme/Kconfig

## Purpose
This top-level NVMe Kconfig file groups NVMe support and includes common, host, and target configuration menus.

## Important APIs/Data Structures
- `menu "NVME Support"` scopes all NVMe options.
- `source "drivers/nvme/common/Kconfig"`, `host/Kconfig`, and `target/Kconfig` include subordinate configuration.

## Control Flow
There is no runtime control flow. Kconfig processing enters the menu, parses the three subordinate files, and closes the menu.

## Dependencies
It depends on the kernel Kconfig build system and the existence of the referenced common, host, and target Kconfig files.

## Integration Points
This file is reached from the broader driver configuration hierarchy and determines whether users can select NVMe common libraries, host transports, and target support.

## Risks
Removing or renaming a sourced file breaks Kconfig parsing. Since common/host/target are all sourced unconditionally, each subordinate Kconfig must guard its own dependencies.

## Test/Build Signals
Signals include `make oldconfig`, `menuconfig`, and allmodconfig parsing this menu without errors and showing NVMe options under the expected menu.

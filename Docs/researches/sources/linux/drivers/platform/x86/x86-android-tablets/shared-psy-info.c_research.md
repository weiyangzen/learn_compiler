# Research: sources/linux/drivers/platform/x86/x86-android-tablets/shared-psy-info.c

## Purpose
`shared-psy-info.c` centralizes reusable power-supply, charger, battery, and USB-ID platform metadata for x86 Android tablets with broken DSDTs. It avoids duplicating common software nodes and platform data across board-specific files.

## Important APIs/Data Structures
Exports include charger/fuel-gauge supplier arrays `tusb1211_chg_det_psy`, `bq24190_psy`, and `bq25890_psy`; fuel-gauge software nodes `fg_bq24190_supply_node` and `fg_bq25890_supply_node`; battery nodes and node groups `generic_lipo_4v2_battery_node`, `generic_lipo_4v2_battery_swnodes`, `generic_lipo_hv_4v35_battery_node`, and `generic_lipo_hv_4v35_battery_swnodes`; bq24190 platform data `bq24190_pdata`; module list `bq24190_modules`; and generic `int3496_pdevs`.

## Control Flow
There is no executable control flow beyond static initialization. Board description files reference these exported nodes and arrays. The common tablet core later registers the software nodes and platform devices and requests any modules listed in `x86_dev_info.modules`.

## Dependencies
The file depends on Linux property/software-node APIs, GPIO machine/property helpers, regulator machine data, `struct bq24190_platform_data`, platform device descriptors, and GPIO chip software-node arrays declared by `x86-android-tablets.h`.

## Integration Points
Lenovo and other tablet board files use the fuel-gauge supply nodes to wire batteries to charger power supplies, the generic LiPo nodes as `monitored-battery` references, `bq24190_pdata` for VBUS regulator setup, `bq24190_modules` for module preloading, and `int3496_pdevs` for micro-USB ID handling.

## Risks
The OCV capacity tables and charge limits are generic approximations; unsuitable reuse can produce inaccurate capacity reporting or unsafe charger limits for a board-specific battery. The `int3496_pdevs` GPIO references assume Bay Trail GPIO software-node indexes and must not be blindly used on other GPIO layouts. Supplier names are string contracts with the charger/fuel-gauge drivers and must match registered power-supply names.

## Test/Build Signals
Build validation should ensure all exported declarations match `shared-psy-info.h` and referenced bq24190/regulator types are available. Runtime signals include fuel gauges showing the expected `supplied-from` relationship, charger drivers consuming monitored-battery properties, INT3496 receiving VBUS/mux/ID GPIOs, and sane capacity/voltage reporting for devices using the generic battery nodes.

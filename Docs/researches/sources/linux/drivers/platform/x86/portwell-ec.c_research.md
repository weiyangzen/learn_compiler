# Research: sources/linux/drivers/platform/x86/portwell-ec.c

## Purpose
This driver supports Portwell boards with an ITE embedded controller reachable through fixed I/O ports. It provides hwmon temperature/voltage readings, eight GPIO lines, and a watchdog timer for supported boards such as the NANO-6064 series.

## Important APIs/Data Structures
`struct pwec_sensor_prop` describes sensor labels, EC registers, and voltage scaling. `struct pwec_board_info` controls visible hwmon channels through bitmasks. The global `pwec_gpio_chip` implements GPIO access, `ec_wdt_dev` defines watchdog operations, and `pwec_chip_info` defines hwmon operations.

## Control Flow
`pwec_init()` checks DMI unless `force=1`, selects board data, registers the platform driver, and creates a `portwell-ec` platform device with board data. `pwec_probe()` reserves the EC I/O range, validates firmware vendor bytes as `PWG`, registers GPIO, optionally registers hwmon, then registers the watchdog. Suspend stops an active watchdog and resume restarts it.

## Dependencies
The file depends on DMI, platform devices, raw I/O port access, managed I/O resource reservation, GPIO driver APIs, hwmon, watchdog, and PM sleep helpers.

## Integration Points
GPIO users see a `portwell-ec-gpio` chip with eight lines. HWMON exposes labelled temperature and voltage inputs according to the selected board mask. Watchdog users interact with the standard watchdog device, with timeout encoded into EC minute/second counters.

## Risks
The EC base address is fixed at `0xe300`, so conflicts or unsupported firmware can cause unsafe reads without the vendor check. GPIO direction changes are intentionally unsupported because changing direction is known to break some boards. Stable multi-byte reads use rollover loops, but EC semantics still determine correctness.

## Test/Build Signals
Build requires GPIO, watchdog, and optional HWMON support. Runtime signals include successful I/O-region reservation, firmware vendor validation, `/sys/class/hwmon` entries, GPIO chip registration, and watchdog registration on a matching DMI board or with `force=1`.

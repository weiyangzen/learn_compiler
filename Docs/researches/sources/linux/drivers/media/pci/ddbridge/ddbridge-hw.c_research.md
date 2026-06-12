# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-hw.c

## Purpose
`ddbridge-hw.c` maps Digital Devices PCI IDs and subsystem IDs to board descriptions and register layouts. It is the board database used during PCI probe to decide how many ports, I2C controllers, quirks, temperature monitors, and MCI resources a card has.

## Important APIs/Data Structures
The file defines `struct ddb_regset` instances for Octopus input, output, DMA, and I2C register windows; `octopus_map` as a `struct ddb_regmap`; many `struct ddb_info` constants for Octopus, Cine, CI, MAX, MAX A8, and MAX SX8 cards; and the `ddb_device_ids[]` table of `struct ddb_device_id`. The exported lookup API is `get_ddb_info(vendor, device, subvendor, subdevice)`.

## Control Flow
At probe time, `ddbridge-main.c` passes PCI ID values to `get_ddb_info`. The function linearly scans `ddb_device_ids[]` and returns the first exact vendor/device/subvendor and matching subdevice, with `0xffff` accepted as wildcard. If no entry matches, it returns `ddb_none`, which still references the Octopus register map but names the card as unknown and requests a newer driver.

## Dependencies
It depends only on `ddbridge.h` and `ddbridge-hw.h`. Constants such as board type IDs and TS quirk flags come from `ddbridge.h`.

## Integration Points
The returned `ddb_info` drives `ddb_i2c_init`, `ddb_ports_init`, board reset sequencing, temperature monitor setup, MCI frontend attachment, and sysfs visibility. `ddbridge-main.c` uses the name for probe logging and reads hardware/regmap IDs through the register layout.

## Risks
Incorrect table entries can make the rest of the driver use wrong port counts, I2C masks, TS quirks, board control bits, or temperature monitor IRQs. Unknown devices still receive a default map, so later code must tolerate minimal information. Adding new hardware requires keeping PCI ID lists in `ddbridge-main.c` and this mapping table consistent.

## Test/Build Signals
Build signals are normal C initialization and prototype checking. Runtime signals are probe logs showing the expected board name and subsequent port discovery matching the physical card. Regression testing should cover unknown cards and each special type using `board_control`, `tempmon_irq`, `mci_ports`, or TS quirks.

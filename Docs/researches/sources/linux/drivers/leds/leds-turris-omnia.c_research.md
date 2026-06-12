# Research: sources/linux/drivers/leds/leds-turris-omnia.c

## Purpose
This I2C driver controls CZ.NIC Turris Omnia front-panel RGB LEDs through the Omnia MCU protocol. It supports multicolor LEDs, an MCU hardware trigger, global brightness sysfs control, and optional gamma correction.

## Important APIs/Data Structures
`struct omnia_led` stores a multicolor class device, RGB subleds, cached channel values, on/hardware-trigger state, and MCU LED register. `struct omnia_leds` stores the I2C client, lock, feature flags, cached sysfs kernfs node, and flexible LED array. MCU access uses `omnia_cmd_write()`, `omnia_cmd_write_u8()`, `omnia_cmd_read_u8()`, and `omnia_cmd_read_u16()`.

## Control Flow
Probe validates child count, allocates private state, discovers sibling MCU features at address `0x2a`, optionally requests a brightness-change IRQ, registers a private `omnia-mcu` trigger, and registers valid child RGB LEDs. LED registration validates `reg` and RGB color, puts each LED into software mode, disables it, sends initial white color, and registers it. Brightness changes calculate RGB channels, avoid redundant color writes, and update MCU on/off state unless hardware trigger owns blinking. Trigger activation sends color if needed and returns LED control to MCU mode; deactivation restores software mode.

## Dependencies
The driver depends on I2C, OF, LED multicolor class, LED triggers, mutexes, sysfs/kernfs, threaded IRQs, and `linux/turris-omnia-mcu-interface.h`.

## Integration Points
DT child nodes define the multicolor LEDs. A sibling MCU I2C client provides feature discovery. Device-level sysfs attributes `brightness` and `gamma_correction` control MCU-wide LED behavior rather than individual LED class brightness.

## Risks
Invalid LED child nodes are skipped with warnings rather than failing probe, so fewer LEDs may register than child count. Feature discovery fails probe if the sibling MCU client is absent. The private trigger changes MCU software/hardware ownership and must stay synchronized with cached `hwtrig` and `on` state. Remove forces all LEDs to default hardware-triggered white.

## Test/Build Signals
Build with LED multicolor and Omnia MCU interface headers. Runtime tests should verify feature probing, RGB child validation, default trigger behavior, brightness and gamma sysfs, IRQ notification for global brightness, and MCU command sequences for software and hardware modes.

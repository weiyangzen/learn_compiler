# Research: sources/linux/drivers/input/touchscreen/cy8ctma140.c

## Purpose

This file implements an I2C input driver for Cypress CY8CTMA140/TMA140 touchscreens. It powers the controller, reads fixed-size finger packets on interrupt, maps firmware contact IDs into multitouch slots, and exposes the device as a direct multitouch touchscreen.

## Important APIs/Data Structures

- `struct cy8ctma140` holds the input device, touchscreen properties, I2C client, two regulators, and unused previous-finger bookkeeping fields.
- `cy8ctma140_report()` parses up to four contacts from the controller packet and reports MT slots, position, and touch width.
- `cy8ctma140_irq_thread()` sends the `CY8CTMA140_GET_FINGERS` command and reads a 31-byte packet with one combined I2C transfer.
- `cy8ctma140_init()` reads firmware info from `CY8CTMA140_GET_FW_INFO`.
- `cy8ctma140_power_up()` and `cy8ctma140_power_down()` manage `vcpin` and `vdd` supplies.

## Control Flow

Probe allocates driver state and input device, configures ABS_MT_POSITION_X/Y and ABS_MT_TOUCH_MAJOR, parses touchscreen properties, initializes four direct MT slots, acquires regulators, powers the chip, installs a devm power-off action, requests the threaded IRQ, queries firmware info, and registers input. On each IRQ, the driver writes command `0x00`, reads the full packet, rejects invalid-buffer packets, clamps supported finger count to four, and reports each contact. Contact offsets are fixed per finger, while contact IDs are packed differently for odd and even contacts. Suspend powers the device down unless it may wake the system; resume powers it back up.

## Dependencies

- I2C combined transfer support for command-plus-read packet retrieval.
- Regulator framework supplies named `vcpin` and `vdd`.
- Input MT slot helpers and `touchscreen_parse_properties()`.
- OF match string `cypress,cy8ctma140` and I2C ID `cy8ctma140`.

## Integration Points

- Device-tree touchscreen properties define coordinate ranges and transforms consumed by `touchscreen_report_pos()`.
- The interrupt line is required because packet reads are event-driven.
- Firmware is assumed to already be flashed; this driver only queries firmware metadata and does not perform downloads.

## Risks

- The packet layout is hard-coded; firmware variants with different offsets or touchkey data would need explicit support.
- Invalid-buffer handling drops the event without synthesizing releases, relying on later valid packets and MT sync to recover.
- Regulator suspend behavior depends on wakeup configuration; wake-capable designs keep power applied.
- The previous-finger fields in the state structure are not used, so they do not provide debounce or release tracking.

## Test/Build Signals

- Build signal: the I2C driver is registered with `module_i2c_driver(cy8ctma140_driver)`.
- Probe signal: firmware info read should log vendor/HW/FW values under debug.
- Runtime signal: IRQs should produce ABS_MT_POSITION_X/Y and ABS_MT_TOUCH_MAJOR events with up to four slots.
- Power-management signal: suspend/resume should disable and enable regulators when wakeup is not enabled.

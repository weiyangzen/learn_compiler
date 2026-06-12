# Research: sources/linux/drivers/leds/leds-lp8860.c

## Purpose
This file implements the TI LP8860 four-channel display backlight LED driver. It registers one LED class device for a display cluster, controls brightness via LP8860 display brightness registers, optionally powers hardware resources, and can program device EEPROM when explicitly requested by a module parameter.

## Important APIs/Data Structures
`struct lp8860_led` stores the mutex, I2C client, LED class device, and regmap. `lp8860_brightness_set()` scales LED brightness to the two-byte display brightness register pair. `lp8860_fault_check()` reads LED and general fault registers and clears latched faults. `lp8860_program_eeprom()` unlocks EEPROM, writes `lp8860_eeprom_disp_regs`, locks EEPROM, and triggers programming. The regmap access table restricts valid register ranges to runtime and EEPROM regions.

## Control Flow
Probe allocates state, requires at least one available child node for LED naming, obtains an optional enable GPIO and optional `vled` regulator, initializes the mutex and I2C regmap, optionally programs EEPROM if `program_eeprom=1`, and registers an LED class device with fwnode-backed naming. Brightness setting locks the device, clears faults, and writes MSB/LSB brightness registers.

## Dependencies
The driver depends on I2C, regmap, LED class registration with `led_init_data`, optional GPIO descriptor support, optional regulator enable, OF child nodes, and module parameters. It matches `"ti,lp8860"` and uses 8-bit register and value widths.

## Integration Points
Device-tree integration provides the LED child node and optional `enable` GPIO and `vled` regulator. User space interacts through the LED class only; there are no custom sysfs attributes. EEPROM programming is controlled by the module parameter and hard-coded register table in this source file.

## Risks
EEPROM programming is intentionally dangerous for production because the table is static source data and the module parameter can cause one-time/nonvolatile changes. The brightness scale computes `brt_val * 255`, effectively producing a 16-bit-ish value up to 65025 rather than the full 65535 range. Fault clearing occurs on every brightness update, which may hide transient fault history from other diagnostics. Probe only uses the first available child node.

## Test/Build Signals
Build signals include successful regmap and regulator API usage. Runtime signals include successful optional regulator/GPIO acquisition, LED registration with default label `:display_cluster`, fault reads/clears without errors, and writes to `LP8860_DISP_CL1_BRT_MSB/LSB` when brightness changes.

# Research: sources/linux/drivers/net/phy/aquantia/aquantia_leds.c

## Purpose

This file implements Aquantia PHY LED control callbacks for phylib. It supports direct brightness control, hardware netdev-trigger rule programming, and LED polarity persistence across PHY reset.

## Important APIs/Data Structures

- `supported_triggers` lists allowed trigger bits: link, link at 100/1000/2500/5000/10000, RX, and TX.
- `aqr_phy_led_brightness_set()` forces an LED on or clears link/activity hardware rules.
- `aqr_phy_led_hw_is_supported()` validates rule masks.
- `aqr_phy_led_hw_control_get()` translates `AQR_LED_PROV(index)` bits into phylib trigger rules.
- `aqr_phy_led_hw_control_set()` maps phylib rules back to LED provisioning bits.
- `aqr_phy_led_polarity_set()` records active-low or active-high choices in `struct aqr107_priv`.

## Control Flow

Brightness setting validates the LED index and writes force-on or off behavior into the provisioning register. Hardware-control get reads the provisioning register and assembles rule bits. Hardware-control set builds a register value from requested rules and writes link/activity fields. Polarity setting validates mode bits, records forced polarity in private bitmaps, and calls `aqr_phy_led_active_low_set()` to program the drive register.

## Dependencies

The file depends on phylib LED APIs, `enum led_brightness`, netdev trigger constants, MDIO MMD helpers, and shared Aquantia LED register definitions/private data from `aquantia.h`.

## Integration Points

`aquantia_main.c` wires these functions into many Aquantia `struct phy_driver` entries. `aqr_gen1_config_init()` later restores polarity state from the private bitmaps after reset, making this file part of reset recovery.

## Risks

`aqr_phy_led_polarity_set()` records active-low and active-high independently; conflicting calls can set both bitmaps unless higher layers avoid contradictory modes. The supported trigger check allows arbitrary combinations of supported bits, which must match hardware semantics. Index validation is limited to `AQR_MAX_LEDS`.

## Test/Build Signals

Build signal is `aquantia_leds.o` always linked into `aquantia.o`. Runtime signals include successful LED class operations for LEDs 0 through 2, correct trigger get/set round trips, force-on/off behavior, and restored polarity after PHY reset or config initialization.

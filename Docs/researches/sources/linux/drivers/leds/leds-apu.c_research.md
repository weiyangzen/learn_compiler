# Research: sources/linux/drivers/leds/leds-apu.c

## Purpose
This file drives the front LEDs on PC Engines APU1 systems. It uses DMI matching to instantiate a platform device and directly maps board-specific GPIO/control addresses.

## Important APIs/Data Structures
`struct apu_param` describes register address, bit mask, and active-low behavior. `struct apu_led_priv` embeds a `led_classdev` plus the mapped register pointer. `struct apu_led_profile` and `struct apu_led_pdata` describe board profiles and allocated LED state.

## Control Flow
`apu_led_init()` checks the DMI table, allocates platform data for the matching profile, registers a simple platform device, and probes the platform driver. Probe maps each LED register, initializes classdev name/default brightness/max brightness, registers it, and writes initial hardware state. Brightness setting reads the MMIO byte, sets or clears the LED bit according to polarity, and writes it back. Exit unregisters class devices and the platform driver/device.

## Dependencies
It depends on DMI, platform devices, MMIO mapping, LED class, and board-specific register constants.

## Integration Points
Integration is intentionally platform-specific: matching DMI strings select the profile and create `platform:leds_apu`. User space sees simple binary LEDs named by the profile.

## Risks
Direct MMIO address use is fragile and board-specific. The global `apu_led` pointer means only one matched platform is expected. Manual init/exit cleanup must match partial registration state.

## Test/Build Signals
Build requires DMI and LED class support. Runtime signals are DMI match detection, platform device creation, successful register mapping, visible LED class devices, correct active-low bit behavior, and clean module unload.

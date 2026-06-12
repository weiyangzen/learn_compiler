# Research: sources/linux/arch/sparc/kernel/central.c

## Purpose
Implements platform drivers for Sunfire-class clock boards and FHC controllers, including LED child device registration and board identification.

## Important APIs/Data Structures
- `struct clock_board` and `struct fhc` capture mapped register blocks, board metadata, and embedded LED platform devices.
- `clock_board_calc_nslots()` derives system slot count from hardware status/version registers.
- `clock_board_probe()` maps clock-board resources and registers a `sunfire-clockboard-leds` child platform device.
- `fhc_probe()` maps FHC registers, determines board number/JTAG-master status, normalizes control bits, and optionally registers a `sunfire-fhc-leds` child device.
- `sunfire_init()` registers both platform drivers at `fs_initcall` time.

## Control Flow
During init the file registers both platform drivers. Probe flow for clock boards maps several register windows, optionally a version register, computes slot count, exposes the LED control register as a child platform device, and logs the platform size. FHC probe maps registers, determines whether the controller is central or subordinate, resolves board numbering either from hardware or OF properties, conditionally registers an LED child device, updates the control register to clear disable bits, and logs board/version/manufacturer data.

## Dependencies
Depends on OF/platform-device infrastructure and UPA/FHC register definitions from `<asm/fhc.h>` and `<asm/upa.h>`.

## Integration Points
Bridges firmware-described central/FHC hardware into Linux child LED devices and board-management setup on Sunfire/Starfire/Wildfire systems.

## Risks
Resource mapping and board-number logic are platform-specific. The driver embeds child `platform_device` instances in parent state, so lifetime assumptions matter. Register writes that clear `AOFF`, `BOFF`, or `SLINE` bits directly affect board control state.

## Test/Build Signals
Build signal is `central.o` under `CONFIG_SPARC64`. Runtime signals include successful platform-driver probe, slot-count logging, and LED child-device registration.

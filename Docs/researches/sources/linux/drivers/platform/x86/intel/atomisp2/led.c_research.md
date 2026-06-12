# Research: sources/linux/drivers/platform/x86/intel/atomisp2/led.c

## Purpose
This module turns off and exposes the camera LED GPIO on selected Asus AtomISP2 tablets/laptops where firmware may leave the LED on at boot and ACPI does not describe the LED wiring.

## Important APIs/Data Structures
`atomisp2_leds` and `atomisp2_leds_pdata` describe one `leds-gpio` LED named `atomisp2::camera`. DMI entries select either `asus_t100ta_lookup` or `asus_t100chi_lookup`, both `gpiod_lookup_table` instances that map a GPIO controller pin to the `leds-gpio` device.

## Control Flow
`atomisp2_led_init()` finds a matching DMI entry, installs the selected GPIO lookup table, and registers a platform device named `leds-gpio` with LED platform data. If registration fails, it removes the lookup. Module exit unregisters the platform device and removes the lookup table.

## Dependencies
The driver depends on DMI matching, GPIO lookup tables, the GPIO LED platform driver, platform device registration, and LED class support. It soft-depends on `asus_nb_wmi` so Asus WMI firmware setup runs before this driver turns the LED off.

## Integration Points
The created `leds-gpio` platform device binds to the generic GPIO LED driver. Userspace sees a LED class device and can control the repurposed camera LED through standard LED sysfs interfaces.

## Risks
GPIO numbers are board-specific and hard-coded; a bad DMI match or wrong GPIO mapping can toggle unrelated hardware. The driver only supports the listed Asus systems. Load order matters because Asus WMI may turn the LED on during initialization.

## Test/Build Signals
Build requires `CONFIG_INTEL_ATOMISP2_LED`, GPIOLIB, and LEDS_GPIO. Runtime signals are DMI match success, creation of the `leds-gpio` platform device, and an LED named `atomisp2::camera` defaulting off.

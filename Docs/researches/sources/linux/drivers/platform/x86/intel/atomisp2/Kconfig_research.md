# Research: sources/linux/drivers/platform/x86/intel/atomisp2/Kconfig

## Purpose
This Kconfig file defines AtomISP2 platform-x86 support symbols for a camera LED helper and a dummy power-management driver on Bay Trail and Cherry Trail systems.

## Important APIs/Data Structures
`INTEL_ATOMISP2_PDX86` is a hidden bool used to include the subdirectory. `INTEL_ATOMISP2_LED` enables the GPIO LED driver and selects the hidden parent. `INTEL_ATOMISP2_PM` enables the PCI dummy PM driver, depends on PCI, IOSF MBI, PM, and excludes the real `INTEL_ATOMISP` driver.

## Control Flow
When either visible option is selected, the hidden parent symbol becomes true and the parent Makefile enters `atomisp2/`. The LED option exposes a platform quirk driver for known DMI systems; the PM option exposes a PCI power gating helper for ISP devices with no active camera driver.

## Dependencies
The LED path needs GPIOLIB and `LEDS_GPIO`. The PM path needs PCI, IOSF mailbox access, and PM runtime/suspend support. The negative dependency on `INTEL_ATOMISP` avoids binding a dummy PM-only driver when a real ISP driver is enabled.

## Integration Points
The symbols map to `intel_atomisp2_led.o` and `intel_atomisp2_pm.o` in the subdirectory Makefile. They integrate with camera LED sysfs via `leds-gpio` and with ISP PCI suspend/resume.

## Risks
LED support is useful only for hard-coded known systems because the GPIO wiring is usually absent from ACPI. The PM driver can disrupt real camera operation if built with a functional AtomISP stack, which is why the Kconfig exclusion matters.

## Test/Build Signals
Kconfig should expose module names `intel_atomisp2_led` and `intel_atomisp2_pm`. Build tests should verify hidden `INTEL_ATOMISP2_PDX86` activates the subdir and that `INTEL_ATOMISP2_PM` is unavailable when `INTEL_ATOMISP` is enabled.

# Research: sources/linux/drivers/pwm/pwm-lpss.h

## Purpose
Private shared header for Intel LPSS PWM wrappers and core. It defines the board description and chip private data used by the PCI/platform wrappers and common implementation.

## Important APIs/Data Structures
- `LPSS_MAX_PWMS` limits supported channels to four.
- `struct pwm_lpss_chip` stores MMIO register base and boardinfo pointer.
- `struct pwm_lpss_boardinfo` defines clock rate, `npwm`, base-unit width, bypass behavior, and AML register-touch quirk.
- Declares exported boardinfo constants and `devm_pwm_lpss_probe()`.

## Control Flow
The header itself has no runtime control flow. It establishes the contract: wrappers map resources and pass boardinfo into `devm_pwm_lpss_probe()`, while the core interprets the board data during apply/get_state.

## Dependencies
Depends on forward declarations from PWM core and standard kernel types. It is included by `pwm-lpss.c`, `pwm-lpss-pci.c`, and `pwm-lpss-platform.c`.

## Integration Points
This is the compile-time interface across the LPSS source files. Exported symbols are namespaced by the implementation, so wrapper modules import `PWM_LPSS`.

## Risks
Changing struct fields or constants affects both wrappers and the core. Boardinfo values are trusted by the core for register width and channel count, so mismatch can cause invalid MMIO offsets or wrong waveform timing.

## Test/Build Signals
Build signals come from successful compilation of all LPSS modules together. ABI-like checks should cover namespace imports and all boardinfo declarations used by PCI/ACPI ID tables.

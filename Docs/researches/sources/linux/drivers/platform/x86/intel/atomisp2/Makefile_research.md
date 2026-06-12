# Research: sources/linux/drivers/platform/x86/intel/atomisp2/Makefile

## Purpose
This Makefile builds the two AtomISP2 platform helper modules selected by the local Kconfig.

## Important APIs/Data Structures
It defines `intel_atomisp2_led-y := led.o` and `intel_atomisp2_pm-y += pm.o`, then maps them to `obj-$(CONFIG_INTEL_ATOMISP2_LED)` and `obj-$(CONFIG_INTEL_ATOMISP2_PM)`.

## Control Flow
Kbuild compiles `led.c` into `intel_atomisp2_led.o` when LED support is enabled and compiles `pm.c` into `intel_atomisp2_pm.o` when dummy power-management support is enabled.

## Dependencies
The Makefile relies entirely on the Kconfig symbols and on both source files being present in the same directory. Subsystem dependencies are enforced by Kconfig, not by make logic.

## Integration Points
The parent Intel Makefile enters this directory through `obj-$(CONFIG_INTEL_ATOMISP2_PDX86) += atomisp2/`, so either child symbol must select the hidden parent.

## Risks
The two modules are independent; if a new AtomISP2 helper is added, both Kconfig selection and this file need updating. The use of `+=` for the PM object is harmless but different from the LED assignment style.

## Test/Build Signals
Expected outputs are `intel_atomisp2_led.o` or `intel_atomisp2_pm.o` depending on config. A targeted kbuild of this directory should not enter it unless the hidden parent is selected.

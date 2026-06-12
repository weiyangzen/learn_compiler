# Research: sources/linux/drivers/thermal/broadcom/Kconfig

## Purpose
This Kconfig fragment defines the Broadcom thermal-driver feature switches. It groups Raspberry Pi/BCM283x, Broadcom STB, Northstar, and Stingray thermal support under per-driver symbols used by the Broadcom thermal Makefile.

## Important APIs/Data Structures
The important symbols are `BCM2711_THERMAL`, `BCM2835_THERMAL`, `BRCMSTB_THERMAL`, `BCM_NS_THERMAL`, and `BCM_SR_THERMAL`. Their dependencies encode architecture and compile-test reachability rather than runtime data structures.

## Control Flow
Kconfig selection controls whether each object is compiled. BCM2711 requires `THERMAL_OF` and `MFD_SYSCON`; BCM2835 requires `HAS_IOMEM` and `THERMAL_OF`; STB and iProc-family drivers primarily depend on their architecture symbols or `COMPILE_TEST`. Northstar and Stingray default to enabled for `ARCH_BCM_IPROC`.

## Dependencies
The fragment depends on architecture symbols such as `ARCH_BCM2835`, `ARCH_BRCMSTB`, and `ARCH_BCM_IPROC`, plus common infrastructure symbols including `THERMAL_OF`, `MFD_SYSCON`, and `HAS_IOMEM`.

## Integration Points
The symbols are consumed by `sources/linux/drivers/thermal/broadcom/Makefile`. They also gate device-tree-bound platform drivers that register thermal zones.

## Risks
Missing dependencies can cause compile-test failures when a C file uses syscon, thermal-of, or I/O helpers. Over-broad defaults can pull in drivers on iProc builds without matching hardware, though platform-device matching limits runtime binding.

## Test/Build Signals
Useful signals are `olddefconfig` visibility for each prompt, `COMPILE_TEST` builds on non-Broadcom platforms, and object inclusion matching the Makefile entries for each selected symbol.

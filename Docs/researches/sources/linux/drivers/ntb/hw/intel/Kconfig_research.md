# Research: sources/linux/drivers/ntb/hw/intel/Kconfig

## Purpose
This Kconfig fragment defines the user-visible build option for the Intel NTB hardware driver. `CONFIG_NTB_INTEL` controls whether the Intel NTB driver is built into the kernel, built as a module, or omitted.

## Important APIs/Data Structures
The only symbol is `config NTB_INTEL`, declared as `tristate "Intel Non-Transparent Bridge support"`. It has a platform dependency on `X86_64` and help text stating support for capable Intel Xeon and Atom hardware.

## Control Flow
Kconfig evaluation exposes the option only when `X86_64` is enabled. If selected as built-in or module, the corresponding Makefile includes the Intel NTB objects. If unset, no Intel NTB hardware implementation is built.

## Dependencies
The symbol depends directly on `X86_64`. It implicitly depends on the parent NTB menu and kernel build system context that includes this Kconfig file. It does not select other symbols in this file.

## Integration Points
`sources/linux/drivers/ntb/hw/intel/Makefile` consumes `CONFIG_NTB_INTEL` through `obj-$(CONFIG_NTB_INTEL)`. The resulting module is `ntb_hw_intel.o`, composed from Gen1, Gen3, and Gen4 implementation objects.

## Risks
The dependency is narrow: non-x86_64 builds cannot enable this driver even if compiling for a test harness. The help text names Xeon and Atom broadly while the listed PCI IDs in the implementation are specific; adding new hardware support requires both PCI IDs and possibly Kconfig wording review.

## Test/Build Signals
Configuration signals are visible in `.config` as `CONFIG_NTB_INTEL=y`, `m`, or unset. Build signals include `ntb_hw_gen1.o`, `ntb_hw_gen3.o`, and `ntb_hw_gen4.o` being compiled and linked into `ntb_hw_intel.o` when the symbol is enabled.

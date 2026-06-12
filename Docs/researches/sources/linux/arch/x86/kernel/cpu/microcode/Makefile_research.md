# Research: sources/linux/arch/x86/kernel/cpu/microcode/Makefile

## Purpose
This Makefile defines the build composition for the x86 microcode subsystem. It selects the common core and vendor-specific microcode loaders based on Kconfig.

## Important APIs/data structures
- `microcode-y := core.o`: the common microcode framework object list.
- `obj-$(CONFIG_MICROCODE) += microcode.o`: emits the composite microcode object when microcode support is enabled.
- Vendor additions:
  - `microcode-$(CONFIG_CPU_SUP_INTEL) += intel.o`
  - `microcode-$(CONFIG_CPU_SUP_AMD) += amd.o`

## Control flow
Kbuild first assembles the `microcode.o` composite from `core.o` plus any vendor objects selected by CPU support options. The whole composite is only linked into the kernel when `CONFIG_MICROCODE` is enabled. Intel and AMD loaders are added independently based on `CONFIG_CPU_SUP_INTEL` and `CONFIG_CPU_SUP_AMD`.

## Dependencies
- Kbuild and the microcode-related Kconfig symbols.
- Vendor loader implementations in sibling `intel.c` and `amd.c`.

## Integration points
- This is the build-time integration layer for early and late microcode loading support.
- The Intel CPU initialization code in `arch/x86/kernel/cpu/intel.c` depends on the resulting microcode infrastructure for revision/platform queries and update policy.

## Risks
- Wrong Kconfig combinations can omit the vendor loader while still leaving generic CPU code expecting microcode support behavior.
- Because the file only expresses composition, behavior bugs here tend to appear as missing capabilities rather than compile failures.

## Test/build signals
- Primary build signal is whether `microcode.o` is linked and whether it contains `core.o` plus the expected vendor object(s).
- Runtime signals are indirect: microcode revision reporting, update availability, and vendor-specific loader initialization depend on this composition.

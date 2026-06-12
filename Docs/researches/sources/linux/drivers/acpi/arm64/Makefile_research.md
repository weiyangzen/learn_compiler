# Research: sources/linux/drivers/acpi/arm64/Makefile

## Purpose
This Makefile wires arm64 ACPI source files into the kernel build according to the relevant configuration symbols.

## Important APIs/data structures
- The key interfaces are the object-selection lines such as `obj-$(CONFIG_ACPI_IORT) += iort.o` and unconditional inclusions `obj-y += dma.o init.o`.
- It also ties `cpuidle.o`, `amba.o`, and `thermal_cpufreq.o` to broader kernel symbols outside this directory.

## Control flow
- There is no runtime flow; the file determines which compilation units are emitted into the final kernel image.
- Optional drivers are selected per feature flag, while `dma.o`, `init.o`, and `thermal_cpufreq.o` are always built for this arm64 ACPI subtree.

## Dependencies
- Depends on Kbuild and on the configuration symbols defined in Kconfig or elsewhere in the tree.

## Integration points
- Serves as the compile-time bridge between configuration and the implementation files in this directory.
- The unconditional inclusion of `init.o` is important because `acpi_arch_init()` orchestrates several optional subsystems.

## Risks
- Incorrect symbol wiring here would manifest as link-time missing references or absent runtime initialization.
- Always-building files such as `dma.o` and `thermal_cpufreq.o` means those files must compile cleanly across all arm64 ACPI configurations.

## Test/build signals
- The main signal is successful Kbuild resolution of the object list under different config combinations.
- Link failures or missing init behavior would point back to object selection mistakes here.

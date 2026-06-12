# Research: sources/linux/drivers/dma/idxd/Makefile

## Purpose
This Makefile assembles the Intel IDXD subsystem from multiple source files, sets the default symbol namespace, and conditionally builds the bus core, main PCI driver, perfmon support, and compatibility shim.

## Important APIs/data structures
- `ccflags-y += -DDEFAULT_SYMBOL_NAMESPACE='"IDXD"'`
- `obj-$(CONFIG_INTEL_IDXD_BUS) += idxd_bus.o`
- `idxd_bus-y := bus.o`
- `obj-$(CONFIG_INTEL_IDXD) += idxd.o`
- `idxd-y := init.o irq.o device.o sysfs.o submit.o dma.o cdev.o debugfs.o defaults.o`
- `idxd-$(CONFIG_INTEL_IDXD_PERFMON) += perfmon.o`
- `obj-$(CONFIG_INTEL_IDXD_COMPAT) += idxd_compat.o`
- `idxd_compat-y := compat.o`

## Control flow
- No runtime flow exists here.
- Build flow:
  - `CONFIG_INTEL_IDXD_BUS` builds the standalone DSA bus layer from `bus.c`.
  - `CONFIG_INTEL_IDXD` builds the main multi-object IDXD driver from init/device/dma/cdev/debugfs/defaults plus other unlisted helpers (`irq.c`, `sysfs.c`, `submit.c`).
  - `CONFIG_INTEL_IDXD_PERFMON` appends perfmon support to the main object.
  - `CONFIG_INTEL_IDXD_COMPAT` builds the compatibility shim from `compat.c`.

## Dependencies
- Kconfig symbols outside this file.
- Source files in this research set, especially [bus.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/bus.c), [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c), [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c), [dma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/dma.c), [cdev.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/cdev.c), [debugfs.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/debugfs.c), [defaults.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/defaults.c), and [compat.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/compat.c).

## Integration points
- The default symbol namespace `"IDXD"` matches exported namespace annotations in `device.c` and `init.c`.
- The split build reflects the architecture: bus core, common PCI/device core, DMAEngine binding, cdev user path, and compatibility userspace/sysfs behavior.

## Risks
- The main `idxd.o` depends on unlisted companion objects (`irq.c`, `sysfs.c`, `submit.c`, `perfmon.h` references), so isolated changes in the researched files must still respect those external contracts.
- Namespace mismatches would surface as modpost/export failures rather than C compile errors.

## Test/build signals
- A successful build of `idxd.o` confirms that the researched files interoperate with the omitted helper objects.
- Modpost success under the `"IDXD"` namespace is a key signal because several exports are `EXPORT_SYMBOL_NS_GPL(..., "IDXD")`.

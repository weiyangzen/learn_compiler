# Research: sources/linux/drivers/hwtracing/ptt/Makefile

## Purpose
The PTT Makefile connects the HiSilicon PTT Kconfig option to its object file.

## Important APIs/data structures
- `obj-$(CONFIG_HISI_PTT) += hisi_ptt.o` builds `hisi_ptt.c` when the option is enabled.

## Control flow
There is no runtime control flow. Kbuild expands the `obj-*` line based on the selected configuration, producing either a built-in object or module object.

## Dependencies
It depends on `CONFIG_HISI_PTT` from the sibling Kconfig file. The resulting object depends on the PCI, perf, DMA, and MMIO APIs used by `hisi_ptt.c`.

## Integration points
This is the only build hook for the PTT driver in this directory. Module metadata and PCI matching are supplied by `hisi_ptt.c`.

## Risks
The file is intentionally minimal; the main risk is build omission if the object name diverges from the source file or Kconfig symbol. There are no per-subobject splits to hide partial build failures.

## Test/build signals
With `CONFIG_HISI_PTT=m`, kbuild should produce `hisi_ptt.ko`. With `CONFIG_HISI_PTT=y`, the object should be linked built-in. With it disabled, no PTT object should be produced.

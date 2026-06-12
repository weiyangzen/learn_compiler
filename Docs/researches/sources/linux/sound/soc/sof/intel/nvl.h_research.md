# Research: sources/linux/sound/soc/sof/intel/nvl.h

## Purpose
This header declares the Nova Lake ops initializer used by the NVL PCI driver.

## Important APIs and Data Structures
- `sof_nvl_set_ops(struct snd_sof_dev *sdev, struct snd_sof_dsp_ops *dsp_ops)` is declared for PCI glue and implemented in `nvl.c`.
- The include guard `__SOF_INTEL_NVL_H` prevents duplicate inclusion.

## Control Flow
There is no runtime control flow in this header. It provides a compile-time interface between `pci-nvl.c` and `nvl.c`.

## Dependencies
The declaration depends on forward-visible `struct snd_sof_dev` and `struct snd_sof_dsp_ops` from included SOF headers in consumers.

## Integration Points
`pci-nvl.c` includes this header and calls `sof_nvl_set_ops()` through its local ops-init wrapper. `nvl.c` exports the implementation under the NVL namespace.

## Risks
Prototype drift between this header and `nvl.c` would break PCI driver builds. Since the header is small, most functional risk lies in the implementation and descriptors.

## Test and Build Signals
Build validation confirms the PCI NVL module can reference the ops initializer. Runtime validation is indirect through successful NVL PCI probe and ops initialization.

# Research: sources/linux/drivers/hwtracing/ptt/Kconfig

## Purpose
This Kconfig file exposes the HiSilicon PCIe Tune and Trace driver option.

## Important APIs/data structures
- `config HISI_PTT` defines a tristate option named "HiSilicon PCIe Tune and Trace Device".
- Dependencies require `ARM64` or 64-bit compile testing, plus `PCI`, `HAS_DMA`, `HAS_IOMEM`, and `PERF_EVENTS`.
- Help text describes a PCIe RCiEP device that supports traffic tuning and tracing TLP headers to memory.

## Control flow
There is no runtime flow. At build configuration time, enabling `HISI_PTT` determines whether `hisi_ptt.o` is built into the kernel or as a module.

## Dependencies
The config dependencies mirror `hisi_ptt.c` requirements: PCI probing, coherent DMA buffers, MMIO register access, and perf AUX/PMU support.

## Integration points
The option feeds `Makefile`, where `obj-$(CONFIG_HISI_PTT) += hisi_ptt.o`. It also controls module availability under the name `hisi_ptt`.

## Risks
Missing `PERF_EVENTS` or DMA/MMIO dependencies would make `hisi_ptt.c` fail to build. Overly broad enablement on unsupported architectures could expose untested direct-DMA/IOMMU assumptions, so the ARM64 and 64-bit compile-test constraint is meaningful.

## Test/build signals
Configuration tests should check built-in, module, and disabled states. A compile-test configuration with required dependencies should build `hisi_ptt.o`; a runtime ARM64 system should expose a perf PMU only when matching PCI hardware is present.

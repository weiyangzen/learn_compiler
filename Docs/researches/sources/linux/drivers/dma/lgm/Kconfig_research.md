# Research: sources/linux/drivers/dma/lgm/Kconfig

## Purpose
This `Kconfig` file defines the configuration gate for the Intel Lightning Mountain DMA driver. It controls whether the LGM centralized DMA controller support is offered to the kernel build.

## Important APIs/Data Structures
- `config INTEL_LDMA` is the sole symbol defined here.
- The symbol depends on `X86 || COMPILE_TEST`.
- It selects `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`.

## Control Flow
- When `INTEL_LDMA` is enabled, Kbuild includes the corresponding object from the sibling `Makefile`.
- The help text documents intended hardware scope: centralized DMA controllers serving on-chip clients such as HSNAND and GSWIP.

## Dependencies
- Build-time dependency on generic DMAengine and virtual-channel infrastructure.
- Architecture dependency is relaxed by `COMPILE_TEST`, which allows non-target compile coverage.

## Integration Points
- This symbol is consumed by `sources/linux/drivers/dma/lgm/Makefile`, which maps it to `lgm-dma.o`.
- It is the user-visible entry point for enabling the runtime driver implemented in `lgm-dma.c`.

## Risks
- Minimal dependency constraints mean compile coverage can happen off-target, but runtime suitability still depends on matching DT/platform data.
- If additional hardware prerequisites are needed later and not reflected here, Kconfig may expose unusable builds.

## Test/Build Signals
- Primary signal is build inclusion: enabling `CONFIG_INTEL_LDMA` should compile `lgm-dma.c`.
- `COMPILE_TEST` support is an explicit signal that maintainers expect build-only validation on non-LGM systems.

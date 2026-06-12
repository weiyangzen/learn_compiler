# Research: sources/linux/drivers/dma/loongson/Makefile

## Purpose
This `Makefile` maps the three Loongson DMA Kconfig symbols to their implementation objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_LOONGSON1_APB_DMA) += loongson1-apb-dma.o`
- `obj-$(CONFIG_LOONGSON2_APB_DMA) += loongson2-apb-dma.o`
- `obj-$(CONFIG_LOONGSON2_APB_CMC_DMA) += loongson2-apb-cmc-dma.o`

## Control Flow
- Each enabled Kconfig symbol causes its matching source file to be built and linked.
- The three drivers are independent build units under one directory-level Makefile.

## Dependencies
- Depends on symbol definitions from `loongson/Kconfig`.
- Indirectly depends on the compile health of the three referenced `.c` files.

## Integration Points
- This is the build-time junction between the Loongson DMA menu options and the runtime drivers.
- It keeps each controller implementation in a separate object, reflecting their distinct hardware models.

## Risks
- Any compile regression in one implementation only affects the corresponding feature flag, but incorrect symbol/object mapping would misbuild the directory.
- The file itself is mechanically simple and low risk.

## Test/Build Signals
- Direct signal is Kbuild behavior when enabling each `CONFIG_LOONGSON*` symbol.
- No runtime logic or tests exist here.

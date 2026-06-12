# Research: sources/linux/drivers/dma/stm32/Makefile

## Purpose
This Makefile binds STM32 DMA-related Kconfig symbols to their compiled objects in the Linux DMA drivers tree.

## Important APIs/Data Structures
- `obj-$(CONFIG_STM32_DMA) += stm32-dma.o`
- `obj-$(CONFIG_STM32_DMAMUX) += stm32-dmamux.o`
- `obj-$(CONFIG_STM32_MDMA) += stm32-mdma.o`
- `obj-$(CONFIG_STM32_DMA3) += stm32-dma3.o`

## Control Flow
The flow is purely build-system driven:
1. Kconfig sets `CONFIG_STM32_*` symbols.
2. The Makefile includes or omits each object accordingly.
3. The selected objects contribute their platform-driver initcalls and runtime behavior to the kernel or module image.

## Dependencies
- Directly depends on the config symbols declared in `Kconfig`.
- Indirectly depends on the corresponding source files existing and compiling.

## Integration Points
- This file is the only link between the STM32 DMA Kconfig symbols in this subtree and the actual compiled driver objects.
- It also reveals that `stm32-mdma.o` remains part of the directory-level build even though it is outside the requested research subset.

## Risks
- Minimal logic means minimal risk, but any symbol/object mismatch here would silently prevent driver registration at runtime.
- Because `STM32_DMA3` is tristate, this Makefile must correctly handle both built-in and modular builds for `stm32-dma3.o`.

## Test/Build Signals
- Successful kernel or module build is the main signal.
- Missing symbols or unresolved references in the mapped objects would surface during compile or link time.

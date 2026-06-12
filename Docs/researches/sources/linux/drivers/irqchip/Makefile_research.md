# Research: sources/linux/drivers/irqchip/Makefile

## Purpose
This Makefile maps IRQ-chip Kconfig symbols to controller implementation objects.

## Important APIs/data structures
The root build rule is `obj-$(CONFIG_IRQCHIP) += irqchip.o`. Relevant subset mappings include `CONFIG_AL_FIC` to `irq-al-fic.o`, `CONFIG_ALPINE_MSI` to `irq-alpine-msi.o`, `CONFIG_ATH79` to `irq-ath79-cpu.o`, `CONFIG_EXYNOS_IRQ_COMBINER` to `exynos-combiner.o`, `CONFIG_ARMADA_370_XP_IRQ` to `irq-armada-370-xp.o`, `CONFIG_ARCH_ASPEED` to the Aspeed IRQ controller objects, `CONFIG_ACLINT_SSWI` to `irq-aclint-sswi.o`, and `CONFIG_APPLE_AIC` to `irq-apple-aic.o`.

## Control flow
Kbuild includes this directory through the kernel build, then conditionally compiles each object according to its Kconfig symbol. Some architecture symbols build multiple related interrupt-controller objects.

## Dependencies
The Makefile relies on dependency correctness in `drivers/irqchip/Kconfig` and architecture Kconfig files. It does not encode dependencies itself.

## Integration points
This file is the build bridge for all IRQCHIP_DECLARE-based drivers in the directory. It ensures selected controller sources are linked early enough for interrupt-controller initialization.

## Risks
Using broad architecture symbols, such as `CONFIG_ARCH_ASPEED`, can compile several controllers together and requires each source to tolerate the platform mix. Missing or stale object mappings would make a Kconfig symbol ineffective.

## Test/build signals
Expected build signals are the presence of the selected `.o` files in the build log or module list. For this subset, enabling the relevant symbols should compile the listed source files without needing unrelated IRQ chip drivers.

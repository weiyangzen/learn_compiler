# Research: sources/linux/arch/arc/plat-tb10x/Kconfig

## Purpose
This Kconfig file enables Abilis TB10x ARC700-based SoC support and selects the pinctrl, GPIO, and interrupt-controller building blocks the platform requires.

## Important APIs/data structures
- `menuconfig ARC_PLAT_TB10X` is the sole platform symbol.
- It selects `PINCTRL`, `PINCTRL_TB10X`, `PINMUX`, `GPIOLIB`, `GPIO_TB10X`, and `TB10X_IRQC`.

## Control flow
- Enabling the platform symbol automatically pulls in the low-level IP blocks needed by the TB10x board code and drivers.

## Dependencies
- The symbol is ARC-platform-specific and assumes the underlying architecture support is already selected elsewhere.

## Integration points
- Drives build inclusion for `tb10x.o` and aligns kernel configuration with the board's expected peripheral controllers.

## Risks
- As with other Kconfig `select` chains, stale or incorrect dependency choices can surface later as driver assumptions rather than immediate config errors.

## Test/build signals
- Successful enablement should expose the platform in menuconfig and result in the TB10x object being compiled.

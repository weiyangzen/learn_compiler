# Research: sources/linux/include/soc/canaan/k210-sysctl.h

## Purpose
Defines Kendryte K210 system controller register offsets and declares early clock initialization. It supports low-level SoC setup of PLLs, clock selection/enables, resets, DMA handshakes, and I/O power modes.

## Important APIs/Data Structures
The header exposes offsets from `K210_SYSCTL_GIT_ID` through `K210_SYSCTL_POWER_SEL`, covering PLL controllers/lock, clock selectors, central and peripheral enables, soft/peripheral resets, thresholds, misc/peripheral controls, SPI sleep, reset status, DMA selectors, and power selection. The sole function is `k210_clk_early_init(void __iomem *regs)`.

## Control Flow
Early boot code maps SYSCTL registers, calls `k210_clk_early_init()` with the base pointer, and later clock/reset drivers use offsets to program PLL and peripheral clock state. The header itself does not encode bit fields, only register locations.

## Dependencies
Uses `void __iomem` in the function prototype; including code must provide Linux MMIO annotations. No explicit includes are present.

## Integration Points
Integrated by K210 RISC-V platform clock and reset initialization code. It is an SoC-specific register map shared between early boot and clock framework code.

## Risks
Only offsets are defined, so bitfield interpretation must come from matching driver code or hardware manuals. Early clock initialization happens before many kernel services are available, so invalid mappings or PLL settings can stop boot. Register names mirror SDK definitions and should not be repurposed for other Canaan SoCs without validation.

## Test/Build Signals
Build signals are K210 platform clock users compiling. Runtime signals include successful early clock setup, PLL lock status, peripheral clock enables matching probed devices, and reset status reflecting expected boot source.

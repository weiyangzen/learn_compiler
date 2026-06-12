# Research: sources/linux/drivers/clk/stm32/stm32mp13_rcc.h

## Purpose
This header is a declarative register map for the STM32MP13 RCC block. It defines MMIO offsets plus bit positions, masks, and shifts for security policy, oscillator control, PLL programming, clock-source selection, bus dividers, peripheral clock selectors, reset lines, enable/low-power gating, and version/ID registers. Its role is to let RCC driver code program the hardware without hard-coded literals.

## Important APIs/data structures
There are no functions or structs. The important interface is the macro set:
- Register offsets such as `RCC_PLL1CR`, `RCC_MPCKSELR`, `RCC_APB1RSTSETR`, `RCC_MP_AHB6ENSETR`, and `RCC_VERR`.
- Bitfield macros such as `RCC_BDCR_LSEON`, `RCC_PLL1CFGR1_DIVN_MASK`, `RCC_MP_CIER_*`, and security-status fields like `RCC_AHB6SECSR_*`.
- `BIT()`/`GENMASK()`-based masks imply the includer performs read/modify/write sequences.

## Control flow
The file has no executable control flow. The effective flow is imposed by consumers: map RCC registers, select sources, poll ready flags, assert/deassert resets, and manage enable or low-power bits using the offset and field definitions from this header.

## Dependencies
The header depends indirectly on kernel bit-manipulation macros such as `BIT()` and `GENMASK()`. It does not include other headers itself, so includers must bring those definitions into scope.

## Integration points
Integration is through STM32 clock/reset drivers that need:
- Oscillator and PLL bring-up via `RCC_OCENSETR`, `RCC_OCRDYR`, and `RCC_PLL[1-4]*`.
- Bus and peripheral clock tree programming via `RCC_*CKSELR` and divider registers.
- Security/isolation policy reporting via `RCC_SECCFGR`, `RCC_APB*SECSR`, and `RCC_AHB*SECSR`.
- Reset and gate control via `RCC_*RST*` and `RCC_MP_*EN*`.

## Risks
The main risk is semantic misuse of raw bitfield constants: a wrong mask, wrong shift, or writing a set register instead of a clear register can misclock or reset hardware. The file is also large and repetitive, so copy/paste drift is a realistic maintenance hazard. Security-related fields amplify the impact of mistakes because they can expose or block peripherals across secure/non-secure domains.

## Test/build signals
There are no local tests or build rules in the file. Build health is indirect: successful compilation of STM32 RCC users validates macro names and basic syntax, while runtime bring-up would validate that register offsets and bitfields match the SoC reference manual.

# Research: sources/linux/arch/mips/lantiq/xway/Makefile

## Purpose
- Defines the XWAY-specific Lantiq object set for clocks, sysctrl, DMA, timers, DCDC, PROM support, and VMMC support.

## Important APIs/Data Structures
- `obj-y := prom.o sysctrl.o clk.o dma.o gptu.o dcdc.o` with an unconditional extra `vmmc.o`.

## Control Flow
- Whenever the XWAY subtree is selected, Kbuild links all of these objects as part of the platform image.

## Dependencies
- Reached through the parent Lantiq Makefile when `CONFIG_SOC_TYPE_XWAY` is active.

## Integration Points
- Build-time inclusion here enables the XWAY clock tree, reset/PMU logic, DMA core, timer clock provider, voltage probe, and DSP/VMMC reservation path.

## Risks
- The unconditional inclusion of `vmmc.o` means any API drift or DMA-reservation problem there can break the entire XWAY build rather than an optional feature module.

## Test/Build Signals
- The object list is the build signal.
- Platform bring-up of DMA, GPTU, USB/PCI clocks, and VMMC memory reservation validates the selection at runtime.

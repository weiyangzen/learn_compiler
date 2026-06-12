# Research: sources/linux/drivers/clk/bcm/clk-bcm63xx.c

## Purpose
This file is a thin Broadcom BCM63xx ARM-side wrapper that binds the BCM63138 ARM PLL DT compatible to the shared iProc ARM PLL implementation.

## Important APIs/data structures
- `bcm63138_armpll_init()`: tiny `__init` wrapper around `iproc_armpll_setup()`.
- `CLK_OF_DECLARE(bcm63138_armpll, "brcm,bcm63138-armpll", ...)`: early registration hook.

## Control flow
When the OF clock framework encounters a `brcm,bcm63138-armpll` node, it invokes `bcm63138_armpll_init()`, which immediately forwards the node to `iproc_armpll_setup()`. All real parsing, MMIO mapping, and `clk_hw` registration happens in the shared helper implementation.

## Dependencies
- Shared iProc ARM PLL helper declarations from `clk-iproc.h`.
- Early OF clock registration infrastructure.
- A matching DT node with the BCM63138 ARM PLL compatible.

## Integration points
- Acts as the SoC-specific glue layer between BCM63xx device trees and the generic iProc ARM PLL driver code.
- Keeps the compatible string mapping local to this Broadcom directory while sharing the implementation with other iProc families.

## Risks
- The wrapper is small, so almost all risk is integration risk: if the compatible string or DT layout changes, the shared helper will never be reached.
- Any expectations `iproc_armpll_setup()` has about register layout or parent clocks must hold for BCM63138 as well.

## Test/build signals
- Build signal: successful compilation validates that the wrapper still matches the shared helper signature.
- Boot signal: a BCM63138 DT should register the ARM PLL clock during early OF scanning.
- Functional signal: the exported rate should match the shared `clk-iproc-armpll.c` readback logic for the platform.

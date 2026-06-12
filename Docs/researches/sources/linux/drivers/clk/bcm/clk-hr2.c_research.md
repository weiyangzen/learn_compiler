# Research: sources/linux/drivers/clk/bcm/clk-hr2.c

## Purpose
This file is the Hurricane 2-specific DT wrapper for the shared iProc ARM PLL implementation.

## Important APIs/data structures
- `hr2_armpll_init()`: tiny `__init` wrapper around `iproc_armpll_setup()`.
- `CLK_OF_DECLARE(hr2_armpll, "brcm,hr2-armpll", ...)`: early registration hook.

## Control flow
When the OF clock framework sees a `brcm,hr2-armpll` node, it calls `hr2_armpll_init()`, which forwards the node to `iproc_armpll_setup()`. No Hurricane-2-specific runtime code exists here beyond the compatible-string binding.

## Dependencies
- Shared iProc ARM PLL declarations from `clk-iproc.h`.
- Early OF clock registration infrastructure.
- A DT node using the Hurricane 2 ARM PLL compatible string.

## Integration points
- Provides the SoC-specific bridge between Hurricane 2 device trees and the generic iProc ARM PLL implementation.
- Keeps the compatible-to-helper mapping local to the Broadcom clock directory.

## Risks
- The wrapper adds no validation of its own, so any DT mismatch or shared-helper assumption failure will surface only in the downstream implementation.
- Because the file is so small, compatible-string drift is the main maintenance hazard.

## Test/build signals
- Build signal: compilation confirms the wrapper still matches the shared helper API.
- Boot signal: an HR2 DT should register the ARM PLL during early OF clock setup.
- Functional signal: reported rates should come from the shared `iproc_armpll_setup()` logic without additional Hurricane-2-specific adjustment.

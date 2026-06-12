# Research: sources/linux/arch/arm/mach-socfpga/self-refresh.S

## Purpose
This assembly file contains the OCRAM-resident routine that drives the SoCFPGA SDRAM controller into and out of self-refresh during suspend. It is designed to run while SDRAM access is unsafe, so it is copied into on-chip RAM before use.

## Important APIs/Data Structures
The exported interfaces are `socfpga_sdram_self_refresh` and `socfpga_sdram_self_refresh_sz`. Important constants define the SDR control-group low-power request/acknowledge offsets and the self-refresh request/acknowledge bit positions.

## Control Flow
The routine enables dynamic clock gating, sets the self-refresh request bit, polls until the acknowledge bit asserts or a maximum loop count is reached, issues barriers, executes `wfi`, clears the self-refresh request on resume, then polls until the acknowledge bit deasserts. It returns a packed value containing the loop counts for enter and exit paths, which the C code uses only for debug logging.

## Dependencies
It depends on being copied to OCRAM by `pm.c`, on being passed the SDR controller base address in `r0`, and on the bootloader having already configured other low-power timing fields as described in the comments. It also relies on ARMv7 CP15 behavior for dynamic clock gating and barriers.

## Integration Points
This file is the low-level execution engine behind `socfpga_pm_suspend()` in `pm.c`. Its size symbol is used to allocate OCRAM and copy exactly the right amount of code.

## Risks
This is high-risk low-level power code: wrong register offsets or ordering can leave SDRAM stuck in or out of self-refresh. Because it runs from OCRAM around a `wfi`, debugging failures is significantly harder than normal kernel code.

## Test/Build Signals
Build signals are successful assembly and correct exposure of the size symbol. Runtime validation is successful suspend/resume with debug loop counts that remain bounded rather than hitting the maximum path repeatedly.

# Research: sources/linux/arch/arm/mach-imx/suspend-imx6.S

## Purpose
- This assembly file implements a low-level Freescale/NXP i.MX path that cannot be expressed safely in ordinary C, such as secure monitor calls, CPU resume, suspend glue, or secondary-core startup.
- It sits at the boundary where the kernel must manage CPU state and physical addressing directly.

## Important APIs/Data Structures
- The primary entry points are `imx6_suspend`.
- Important compile-time helpers include `PM_INFO_PBASE_OFFSET`, `PM_INFO_RESUME_ADDR_OFFSET`, `PM_INFO_DDR_TYPE_OFFSET`, `PM_INFO_PM_INFO_SIZE_OFFSET`, `PM_INFO_MX6Q_MMDC_P_OFFSET`, `PM_INFO_MX6Q_MMDC_V_OFFSET`.

## Control Flow
- Control flow is encoded as a short hand-off sequence between assembler labels that prepares CPU state and then jumps into a generic kernel entry point.
- Because the code runs before normal kernel services are available, each instruction sequence is part of the effective control flow contract.

## Dependencies
- It depends on the included assembler support headers <linux/linkage.h>, <asm/assembler.h>, <asm/asm-offsets.h>, <asm/hardware/cache-l2x0.h>, "hardware.h".
- It also depends on matching C-side data layouts and symbol names remaining stable, especially when the file references globals or resume metadata by offset.

## Integration Points
- Integration happens when machine C code or generic ARM suspend/SMP code branches to these entry labels.
- These files are usually linked only when the relevant Kconfig path is enabled, so they are tightly coupled to the machine's PM or SMP implementation.

## Risks
- Assembly paths are sensitive to calling convention, physical versus virtual address assumptions, and exact register usage, so regressions often fail as hard hangs instead of recoverable errors.
- These files usually sit on suspend, resume, or secondary CPU paths where debugging visibility is poor and normal kernel safety nets are unavailable.

## Test/Build Signals
- Assembly build success is the first signal: the file must assemble cleanly with the ARM architecture and configuration assumptions used by this machine family.
- Functional validation comes indirectly through suspend, resume, SMP bring-up, or FIQ paths that branch into these entry points.

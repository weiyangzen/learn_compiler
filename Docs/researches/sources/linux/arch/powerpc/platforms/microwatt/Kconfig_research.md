# Research: sources/linux/arch/powerpc/platforms/microwatt/Kconfig

## Purpose
Defines the top-level support switch for Microwatt SoC platforms. It captures the architectural assumptions for FPGA-based 64-bit Microwatt systems.

## Important APIs/Data Structures
The central symbol is `config PPC_MICROWATT`. It selects `PPC_XICS`, native ICS/ICP support, `PPC_UDBG_16550`, and `COMMON_CLK`.

## Control Flow
When enabled under `PPC_BOOK3S_64`, kbuild and the architecture tree include the Microwatt platform directory and the interrupt model it expects. The selected XICS support determines how `setup.c` and `smp.c` later initialize interrupts and secondary CPUs.

## Dependencies
Depends on 64-bit Book3S PowerPC support and indirectly on XICS infrastructure, serial debug, and common clock code. It has no code itself, but it shapes the entire Microwatt build surface.

## Integration Points
Feeds the Microwatt `Makefile` and all platform files in the directory. The selected symbols line up directly with `microwatt_init_IRQ()`, `microwatt_init_smp()`, and the board’s debug and clock assumptions.

## Risks
If the selected interrupt infrastructure changes, Microwatt boot code can fail even though the platform files still compile. Because the help text is minimal, the symbol also carries implicit expectations about FPGA-based deployments that are not restated elsewhere.

## Test/Build Signals
Build signal is successful configuration exposure and inclusion of Microwatt objects when the symbol is set. Runtime signal is successful XICS initialization and machine probing on Microwatt-compatible device trees.

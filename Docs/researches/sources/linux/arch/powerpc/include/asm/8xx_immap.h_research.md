# Research: sources/linux/arch/powerpc/include/asm/8xx_immap.h

## Purpose
Defines the integrated memory map for MPC8xx-class SoCs. It provides C structs and register bit macros for memory controller, timers, CPM, FEC, LCD, I2C, I/O ports, and the top-level `immap_t` layout.

## Important APIs/Data Structures
Important data structures are `pcmcia_conf`, `mem_ctlr`, `sys_int_timers`, `clk_and_reset`, `vid823`, `lcd`, `i2c`, `cpm_ic`, `io_port`, `scc`, `smc`, `fec`, `comm_proc`, and the root `immap_t`. Important macros include BR/OR chip-select fields, timer status bits like `TBSCR_*`, RTC/PIT bits, and the exported `mpc8xx_immr` pointer.

## Control Flow
There is no executable control flow; the file describes a fixed hardware register layout. Runtime users map `mpc8xx_immr`, cast offsets through `immap_t`, and then manipulate device sub-blocks via the provided bit definitions.

## Dependencies
Depends on PowerPC type definitions, `__iomem`, and consumers that understand MPC8xx hardware. The layout is tightly coupled to the underlying SoC manual and to code that assumes packed register ordering.

## Integration Points
Used by low-level 8xx platform, CPM, Ethernet, LCD, timer, and boot code to access device registers through a common memory map. It is a foundational architecture header for drivers and early platform setup in the 8xx family.

## Risks
Main risks are stale register definitions, structure layout mismatches, and accidental misuse of reserved bits. Because this header mirrors hardware directly, any offset or width mistake can cause non-obvious device failures.

## Test/Build Signals
Build signal is broad inclusion without type/layout breakage in 8xx platform code. Runtime validation usually comes from board bring-up, peripheral probe success, and correct register programming on real hardware rather than unit tests.

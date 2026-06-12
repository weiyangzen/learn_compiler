# Research: sources/linux/arch/powerpc/include/asm/cpm1.h

## Purpose
Defines MPC8xx CPMv1 command encodings, parameter-RAM layouts, UART/SCC/SMC register bitfields, interrupt vectors, and clock/GPIO helper interfaces.

## Important APIs/data structures
Major items are `mk_cr_cmd()`, exported `cpmp`, `cpm_setbrg()`, `cpm_load_patch()`, `cpm_reset()`, parameter-RAM offsets like `PROFF_*`, structs such as `smc_uart`, `smc_centronics`, `scc_param`, `scc_enet`, `scc_uart`, `iic`, `risc_timer_pram`, numerous `SMCMR_*`, `SCC_GSMR*`, and `CPMVEC_*` constants, plus enums and helpers for `cpm1_set_pin()`, `cpm1_clk_setup()`, and GPIO chip registration.

## Control flow
The header itself is declarative, but it drives CPM programming flow: software composes command-register values with `mk_cr_cmd()`, uses `PROFF_*` offsets to locate parameter RAM blocks, configures BRGs and SCC/SMC modes with bitfield macros, and wires clocks/pins through the exported setup functions.

## Dependencies
Depends on `linux/init.h`, `asm/8xx_immap.h`, `asm/ptrace.h`, and the shared CPM wrapper `asm/cpm.h`.

## Integration points
Consumed by MPC8xx serial, networking, I2C, timer, and GPIO code as the canonical hardware layout header for CPM1.

## Risks
This file encodes raw hardware layout and many overlapping mode bits. Misusing parameter offsets or mode fields can corrupt shared DPRAM or misconfigure multi-function channels. It also mixes declarations for several peripheral personalities in one namespace.

## Test/build signals
Build signals include CPM1 driver compilation and structure-size assumptions in peripheral code. Runtime confidence comes from UART bring-up, SCC/FEC traffic, timer interrupts, and pinmux/clock routing on MPC8xx boards.

# Research: sources/linux/arch/powerpc/include/asm/cpm2.h

## Purpose
Supplies the CPMv2 hardware contract for PowerQUICC II class parts: command encoding, BRG helpers, parameter-RAM offsets, peripheral parameter structures, clock routing, and pin setup interfaces.

## Important APIs/data structures
Key pieces are `mk_cr_cmd()`, exported `cpmp`, `cpm2_reset()`, `__cpm2_setbrg()`, inline `cpm_setbrg()` and `cpm2_fastbrg()`, many `PROFF_*` offsets, structs such as `smc_uart_t` and other CPM channel parameter blocks in the file, plus enums `cpm_clk_dir`, `cpm_clk_target`, `cpm_clk`, and setup hooks `cpm2_clk_setup()`, `cpm2_smc_clk_setup()`, and `cpm2_set_pin()`.

## Control flow
Callers build command-register values from page/sub-block/opcode fields, program BRGs through the inline wrappers, locate parameter RAM via `PROFF_*`, and then configure pins and clock routes before enabling channel-specific state machines.

## Dependencies
Depends on `asm/immap_cpm2.h`, `asm/cpm.h`, and `sysdev/fsl_soc.h`, and is kernel-only.

## Integration points
Used by CPM2 serial, network, DMA, MCC, FCC, and GPIO/pinmux code across Freescale PowerPC SoCs.

## Risks
Like `cpm1.h`, this is raw hardware description with dense bit reuse. Incorrect page/sub-block encodings, bad parameter-RAM offsets, or mismatched clock targets can break unrelated peripherals because CPM resources are heavily shared.

## Test/build signals
Build coverage comes from CPM2 peripheral drivers. Runtime confidence comes from successful serial and network operation, DMA channel bring-up, and correct clock/pin routing on CPM2 systems.

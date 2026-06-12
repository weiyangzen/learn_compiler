# Research: sources/linux/drivers/clk/mediatek/clk-fhctl.c

## Purpose
This file implements the shared FHCTL backend for MediaTek PLL frequency hopping and spread-spectrum clocking. It is the low-level control layer that programs FHCTL register blocks, coordinates hopping with PLL PCW/post-divider state, and exposes a reusable `fh_operation` table.

## Important APIs/Data Structures
Important structures are `struct fhctl_offset`, `struct fh_pll_regs`, `struct fh_pll_data`, `struct fh_pll_state`, `struct mtk_clk_pll`, and `struct mtk_fh`. Exported APIs are `fhctl_get_offset_table()`, `fhctl_get_ops()`, and `fhctl_hw_init()`, while internal work is centered on `fhctl_set_ssc_regs()`, `hopping_hw_flow()`, `fhctl_hopping()`, and `fhctl_ssc_enable()`.

## Control Flow
Initialization selects one of two register-layout tables and primes the FHCTL block in `fhctl_hw_init()`. SSC enable/disable programs CFG, DDS, and update-limit registers under a spinlock; hopping first disables SSC if active, stages FHCTL ownership and slopes, writes a new DDS target, polls `reg_mon` for convergence, copies the monitored DDS back into the PLL PCW register, then optionally restores SSC and post-divider state.

## Dependencies
The implementation depends on MMIO accessors, `readl_poll_timeout_atomic()`, the generic MediaTek PLL layer from `clk-pllfh.h` and `clk-mtk.h`, and external lock ownership supplied in `struct mtk_fh`. It assumes the surrounding PLL descriptions provide valid masks, slope constants, and trigger bits.

## Integration Points
This file is not a provider by itself; it is consumed by the PLLFH layer that binds FHCTL instances to specific PLLs. The returned `fh_operation` table lets SoC FH users reuse common hopping logic while varying only data tables and register mappings.

## Risks
This is timing- and sequencing-sensitive hardware code. Wrong masks, bad post-divider ordering, or poll timeouts can desynchronize FHCTL state from the underlying PLL state; the code logs diagnostics, but a failure here can leave clocks unstable.

## Test/Build Signals
Build success depends on the FHCTL-specific configuration path and shared PLLFH headers. Runtime signals include successful monitor convergence, absence of timeout warnings, and stable restore of SSC state after a hop.

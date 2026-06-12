# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_2420_data.c

## Purpose
`omap_hwmod_2420_data.c` provides OMAP2420-specific hwmod declarations and interconnect link arrays. It describes the 2420-only modules layered on top of common OMAP2xxx classes/IP blocks and supplies the `omap2420_hwmod_init()` entry point that registers the relevant OCP graph with the hwmod core.

## Important APIs/data structures
- OMAP2420-local class or module definitions include `iva1_hwmod_class`, `dsp_hwmod_class`, `i2c_class`, `omap2420_mcbsp_hwmod_class`, and `omap2420_msdi_hwmod_class`.
- Per-module `struct omap_hwmod` records cover `iva`, `dsp`, `i2c1`, `i2c2`, `mailbox`, `mcbsp1`, `mcbsp2`, `msdi1`, and `hdq1w`, plus reset-line arrays for IVA and DSP.
- `mcbsp_opt_clks[]` and class sysconfig blocks describe optional clocks and register offsets required by MCBSP, I2C, and MSDI IPs.
- OMAP2420-specific `struct omap_hwmod_ocp_if` links connect these modules to shared interconnect hwmods such as `omap2xxx_l3_main_hwmod`, `omap2xxx_l4_core_hwmod`, and `omap2xxx_l4_wkup_hwmod`.
- `omap2420_hwmod_ocp_ifs[]` is the authoritative registration list consumed by `omap_hwmod_register_links()`.
- `omap2420_hwmod_init()` calls `omap_hwmod_init()` and then registers the link array.

## Control flow
- File execution is data driven until `omap2420_hwmod_init()` is invoked during machine init.
- `omap2420_hwmod_init()` initializes the common hwmod core, then passes `omap2420_hwmod_ocp_ifs[]` to `omap_hwmod_register_links()`.
- Link registration causes the hwmod core to auto-register all referenced master/slave modules, including common OMAP2xxx modules listed in the same array such as timers, UARTs, DSS pieces, RNG, SHAM, AES, GPIOs, watchdog, and GPMC.
- During later global hwmod setup, the core reads this file’s class sysconfig data, PRCM offsets, clock names, reset lines, and flags to drive resets and post-setup state transitions.

## Dependencies
- Depends on `omap_hwmod.h` plus shared OMAP2 interconnect/IP declarations from `l3_2xxx.h`, `l4_2xxx.h`, and `omap_hwmod_common_data.h`.
- Uses device-specific reset helpers from `i2c.h`, `mmc.h`, and `wd_timer.h`.
- Consumes PRCM register bit definitions from `cm-regbits-24xx.h` and `prm-regbits-24xx.h`.
- Pulls Linux platform data for I2C through `linux/platform_data/i2c-omap.h`.

## Integration points
- Reuses common OMAP2xxx hwmods and OCP links from `omap_hwmod_2xxx_ipblock_data.c` and `omap_hwmod_2xxx_interconnect_data.c`; this file only supplies the 2420 deltas.
- The link array includes both local links and shared common links, making this file the composition point for an OMAP2420 boot graph.
- Flags here directly affect core runtime behavior: `HWMOD_16BIT_REG` changes access width, `HWMOD_BLOCK_WFI` blocks deep CPU idle around `i2c1`, and `OCPIF_SWSUP_IDLE` on the HDQ path changes interface-clock handling.

## Risks
- The file comment already notes unresolved L3 crossbar/shared-link differences.
- `i2c1` explicitly carries `HWMOD_BLOCK_WFI` because transfers can fail if the MPU enters WFI; this is a behavioral workaround, not a root-cause fix.
- `omap2420_l4_core__hdq1w` sets `.flags = OMAP_FIREWALL_L4 | OCPIF_SWSUP_IDLE`; in `struct omap_hwmod_ocp_if`, firewall configuration normally lives in `.fw`, so the mixed use of a firewall bit in the generic flags field is easy to misread and may reflect historical layering quirks.
- The file is static platform data with no compile-time guarantee that clock names or PRCM bits still match the rest of the platform integration.

## Test/build signals
- Build signal: `omap2420_hwmod_init()` must link against `omap_hwmod_init()` and `omap_hwmod_register_links()`, and all referenced common hwmods/OCP links must resolve.
- Runtime signal: successful boot on OMAP2420 should register every entry in `omap2420_hwmod_ocp_ifs[]`, reset modules like I2C/MSDI via class callbacks, and honor special flags such as 16-bit register accesses and WFI blocking.
- There are no direct tests in this file; failures would appear as registration warnings, bad reset sequencing, or broken clocks/interconnect access on 2420 hardware.

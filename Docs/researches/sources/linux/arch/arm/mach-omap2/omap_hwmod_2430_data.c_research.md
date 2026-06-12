# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_2430_data.c

## Purpose
`omap_hwmod_2430_data.c` describes the OMAP2430-specific hwmods and OCP links that extend the shared OMAP2xxx baseline. It adds 2430-only modules such as USB HS OTG, MMC HS instances, GPIO5, MCSPI3, expanded MCBSP coverage, and revised IVA/I2C integration, then registers the composed topology through `omap2430_hwmod_init()`.

## Important APIs/data structures
- Local class/sysconfig definitions include `i2c_class`, `usbotg_class`, `omap2430_mcbsp_hwmod_class`, and `omap2430_mmc_class`.
- Per-module `struct omap_hwmod` records cover `iva`, `i2c1`, `i2c2`, `gpio5`, `mailbox`, `mcspi3`, `usb_otg_hs`, `mcbsp1`-`mcbsp5`, `mmc1`, `mmc2`, and `hdq1w`.
- Optional clock arrays support MCBSP and MMC modules; reset lines are declared for IVA.
- `omap2430_hwmod_ocp_ifs[]` collects all shared and 2430-specific `struct omap_hwmod_ocp_if` links, including the unusual USBHSOTG master-to-L3 path and the standard L4-facing slave interfaces.
- `omap2430_hwmod_init()` is the one-shot registration entry point.

## Control flow
- Like the 2420 file, most content is declarative until `omap2430_hwmod_init()` runs.
- `omap2430_hwmod_init()` invokes `omap_hwmod_init()` and then `omap_hwmod_register_links(omap2430_hwmod_ocp_ifs)`.
- That single link-array registration implicitly registers both common OMAP2xxx modules and the 2430-specific modules defined here.
- Later hwmod core setup uses this file’s class sysconfig, PRCM data, and flags to choose reset behavior, interface-clock policy, and idle handling for each module.

## Dependencies
- Includes `omap_hwmod.h`, shared class/IP declarations from `omap_hwmod_common_data.h`, and common interconnect/module records via `l3_2xxx.h`.
- Consumes 24xx PRCM bit definitions from `prm-regbits-24xx.h` and `cm-regbits-24xx.h`.
- Uses device-specific reset/platform helpers from `i2c.h` and `wd_timer.h`.
- Pulls Linux platform data types for I2C and HSMMC via `linux/platform_data/i2c-omap.h` and `linux/platform_data/hsmmc-omap.h`.

## Integration points
- Reuses the common OMAP2xxx graph from `omap_hwmod_2xxx_ipblock_data.c` and `omap_hwmod_2xxx_interconnect_data.c`, then layers 2430-only modules and links on top.
- The USB OTG block is integrated through both an L4 control path and a separate master path to L3, which matters for reset and transaction topology.
- Flags encode important policy:
  - `HWMOD_CONTROL_OPT_CLKS_IN_RESET` on GPIO5 and MMC1 enables optional clocks during reset.
  - `HWMOD_NO_OCP_AUTOIDLE | HWMOD_SWSUP_SIDLE | HWMOD_SWSUP_MSTANDBY` on `usb_otg_hs` forces software-managed idle due to erratum i479.

## Risks
- The file carries a notable clocking caveat for 2430 I2CHS: the CM_FCLKEN/ICLKEN registers do not follow the usual pattern, so the comment explicitly says plain PRCM metadata is insufficient once clock handling moves deeper into hwmod.
- The USB OTG entry encodes a documented hardware erratum. Any change that re-enables normal autoidle or smart-idle assumptions risks reintroducing broken `idle_req/idle_ack` behavior.
- The same comment as 2420 remains: L3 crossbar/shared-link modeling is unresolved.
- As with other static hwmod tables, incorrect clock names or IDLEST bits will only fail at runtime.

## Test/build signals
- Build signal: all referenced common hwmods, local module records, and `omap2430_hwmod_init()` symbols must resolve.
- Runtime signal: booting on OMAP2430 should register the full `omap2430_hwmod_ocp_ifs[]` graph, preserve the USB erratum workaround, and exercise 2430-only modules like `mcspi3`, `gpio5`, and HS MMC.
- No explicit tests are defined here; verification depends on platform boot, peripheral probe success, and absence of hwmod registration/reset warnings.

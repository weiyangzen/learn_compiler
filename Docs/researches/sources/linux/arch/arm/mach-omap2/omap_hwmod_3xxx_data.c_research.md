# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_3xxx_data.c

## Purpose
`omap_hwmod_3xxx_data.c` is the large SoC-family data source for OMAP3-class parts. It declares OMAP3xxx-specific hwmods, classes, OCP interfaces, per-family/per-revision registration arrays, and the `omap3xxx_hwmod_init()` routine that selects the correct topology for 34xx, 36xx, and AM35xx variants.

## Important APIs/data structures
- Local `struct omap_hwmod` declarations cover core fabrics (`l3_main`, `l4_core`, `l4_per`, `l4_wkup`, `l4_sec`), MPU, IVA2, debugss, timers, watchdog, UARTs including variant-specific UART4 entries, DSS blocks, I2C, GPIO1-6, MCBSP1-5 plus sidetone blocks, SmartReflex, mailbox, MCSPI, MMC, USB host/TLL, HDQ1W, SAD2D, GPMC, SHAM, SSI, and AM35xx MDIO/EMAC.
- Local classes/sysconfig tables capture many OMAP3-specific register layouts, including SmartReflex, DSI, mailbox, MMC, USB host/TLL, GPIO, MCBSP, and SHAM.
- Numerous `struct omap_hwmod_ocp_if` objects describe interconnect edges across L3/L4 domains and variant-specific peripherals.
- Registration arrays are split by scope:
  - `omap3xxx_hwmod_ocp_ifs[]` for links common to all OMAP3-class parts.
  - Family arrays such as `omap34xx_hwmod_ocp_ifs[]`, `omap36xx_hwmod_ocp_ifs[]`, and `am35xx_hwmod_ocp_ifs[]`.
  - Revision arrays such as `omap3430es1_hwmod_ocp_ifs[]`, `omap3430es2plus_hwmod_ocp_ifs[]`, `omap3430_pre_es3_hwmod_ocp_ifs[]`, `omap3430_es3plus_hwmod_ocp_ifs[]`.
  - Specialized arrays such as `omap34xx_sham_hwmod_ocp_ifs[]`, `omap36xx_sham_hwmod_ocp_ifs[]`, `am35xx_sham_hwmod_ocp_ifs[]`, and `omap3xxx_dss_hwmod_ocp_ifs[]`.
- `omap3xxx_hwmod_is_hs_ip_block_usable()` gates secure IP exposure using DT availability or GP-device heuristics.
- `omap3xxx_hwmod_init()` is the family selector and registration driver.

## Control flow
- `omap3xxx_hwmod_init()` first calls `omap_hwmod_init()` and registers `omap3xxx_hwmod_ocp_ifs[]`, the base graph common to all OMAP3-class chips.
- It reads `omap_rev()` and selects one family array plus one SHAM array based on the exact silicon family: 34xx, 36xx, or AM35xx. Unknown revisions trigger `WARN` and `-EINVAL`.
- If DT permits access to the secure crypto block, `omap3xxx_hwmod_is_hs_ip_block_usable()` allows registration of the selected SHAM link array.
- The function then applies revision-specific arrays for 3430 ES1, ES2+, and pre-ES3 versus ES3+ MMC topology differences.
- DSS-specific links are deliberately registered last because comments state DSS code assumes `dss_core` is already handled before child DSS blocks; otherwise bootloader-enabled DISPC may be reset in a dangerous order and cause unrecoverable L3 errors.

## Dependencies
- Depends on `omap_hwmod.h`, `omap_hwmod_common_data.h`, `soc.h`, OMAP3 interconnect headers `l3_3xxx.h` and `l4_3xxx.h`, plus 34xx CM/PRM bit definitions.
- Uses device-specific helpers from `i2c.h` and `wd_timer.h`.
- Includes Linux platform data for I2C, HSMMC, and SmartReflex.
- Depends on DT helpers from the hwmod core indirectly through SHAM availability probing.

## Integration points
- This file is the OMAP3-family composition layer, combining shared classes from `omap_hwmod_2xxx_3xxx_ipblock_data.c` with OMAP3-only module and link records.
- `omap3xxx_hwmod_init()` is sensitive to both silicon revision and DT availability, so the final registered graph is the product of compiled data, runtime chip ID, and DT status fields.
- Many downstream drivers depend on the exact module names and link ordering here, especially DSS, USB host/TLL, MMC variant splits, UART4 on 36xx/AM35xx, and AM35xx Ethernet pieces.

## Risks
- This file has the highest topology complexity in the subset. Family, revision, and DT-gated paths can diverge significantly, making subtle regressions easy.
- SHAM exposure is heuristic. The file comments explicitly state there is no fully reliable accessibility test, so secure-IP availability may still be misdetected on some boards.
- DSS ordering is known fragile; the in-file comment documents a concrete unrecoverable L3 error risk if registration/setup order changes.
- Static data volume is large, and many modules carry board- or revision-specific flags and optional clocks; compile success alone gives weak assurance.

## Test/build signals
- Build signal: this file must resolve a very large symbol graph of common classes, helper callbacks, PRCM constants, and link arrays.
- Runtime signal: `omap3xxx_hwmod_init()` should choose the correct array set for the detected revision, only register secure SHAM when allowed, and avoid DSS ordering failures.
- Effective validation requires boot coverage across multiple families and revisions, not just one OMAP3 board, because the file contains 34xx, 36xx, and AM35xx branches.

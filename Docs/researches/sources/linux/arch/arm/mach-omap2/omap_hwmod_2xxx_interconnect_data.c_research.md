# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_2xxx_interconnect_data.c

## Purpose
`omap_hwmod_2xxx_interconnect_data.c` defines the common OMAP2xxx OCP interconnect edges that tie together shared IP blocks and fabrics such as MPU, L3, L4, DSS, timers, UARTs, SPI, RNG, SHAM, and AES. It is the shared link layer used by both OMAP2420 and OMAP2430 registration arrays.

## Important APIs/data structures
- Every object in the file is a `struct omap_hwmod_ocp_if` describing one master/slave relation, optional interface clock, allowed users, optional software-idle handling, and sometimes firewall metadata.
- Key shared links include:
  - `omap2xxx_mpu__l3_main` for the MPU entry into the fabric.
  - `omap2xxx_l3_main__l4_core` and `omap2xxx_l4_core__l4_wkup` for the main interconnect hierarchy.
  - Peripheral paths such as `omap2_l4_core__uart1/2/3`, `omap2xxx_l4_core__mcspi1/2`, and `omap2xxx_l4_core__timer3` through `timer12`.
  - DSS-related links with firewall annotations, including `omap2xxx_dss__l3`, `omap2xxx_l4_core__dss`, `omap2xxx_l4_core__dss_dispc`, `omap2xxx_l4_core__dss_rfbi`, and `omap2xxx_l4_core__dss_venc`.
  - Security/crypto links `omap2xxx_l4_core__rng`, `omap2xxx_l4_core__sham`, and `omap2xxx_l4_core__aes`.

## Control flow
- The file itself has no init function; instead, OMAP2420 and OMAP2430 files insert pointers to these common link objects into their SoC-specific `*_hwmod_ocp_ifs[]` arrays.
- During `omap_hwmod_register_links()`, each referenced link causes the hwmod core to register both endpoint modules and attach the link to the slave hwmod’s `slave_ports` list.
- Later setup and runtime code use the registered link metadata to locate interface clocks, infer sleep dependencies, and find MPU-visible register target paths.

## Dependencies
- Depends on `omap_hwmod.h`, shared interconnect/module declarations from `l3_2xxx.h`, `l4_2xxx.h`, and `omap_hwmod_common_data.h`.
- Uses `linux/sizes.h` and firewall constants such as `OMAP2_L3_CORE_FW_CONNID_DSS` and `OMAP2420_L4_CORE_FW_*` from included headers.

## Integration points
- This is a composition file rather than a platform entry point. It is consumed wholesale by OMAP2420 and OMAP2430 init arrays.
- Firewall metadata under `.fw.omap2` informs access-control configuration for DSS-related paths.
- Interface clock names defined here must match the clock framework and are later resolved by the hwmod core during `_init_interface_clks()`.

## Risks
- The opening comment notes unresolved crossbar/shared-link modeling on L3, so the graph is a simplification.
- Several clocks and firewall regions are encoded as string/bit metadata only; mistakes will compile but break bus access, idle handling, or display bring-up.
- `omap2xxx_l4_core__dss_venc` sets `OCPIF_SWSUP_IDLE`, so its interface clock semantics differ from the default path and rely on hwmod core special handling.

## Test/build signals
- Build signal: all referenced shared hwmods and constants must resolve so that OMAP2420/2430 arrays can link.
- Runtime signal: successful registration of OMAP2xxx shared fabrics and peripherals, especially DSS and timer paths, validates these edges.
- No standalone tests exist; regressions appear as missing hwmods, failed clock lookup, or incorrect PM behavior on OMAP2-class boards.

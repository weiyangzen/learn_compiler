# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_2xxx_ipblock_data.c

## Purpose
`omap_hwmod_2xxx_ipblock_data.c` defines the common OMAP2xxx hardware module inventory and shared class metadata used by both OMAP2420 and OMAP2430. It provides reusable `struct omap_hwmod` instances for the core fabrics, timers, watchdog, UARTs, DSS components, GPIOs, MCSPI, GPMC, RNG, SHAM, and AES.

## Important APIs/data structures
- Shared class/sysconfig descriptions include `omap2_dispc_hwmod_class`, `omap2xxx_timer_hwmod_class`, `omap2xxx_wd_timer_hwmod_class`, `omap2xxx_gpio_hwmod_class`, `omap2xxx_mailbox_hwmod_class`, `omap2xxx_mcspi_class`, and `omap2xxx_gpmc_hwmod_class`.
- Core fabric hwmods: `omap2xxx_l3_main_hwmod`, `omap2xxx_l4_core_hwmod`, `omap2xxx_l4_wkup_hwmod`, `omap2xxx_mpu_hwmod`.
- Shared peripheral hwmods include:
  - `omap2xxx_timer3_hwmod` through `omap2xxx_timer12_hwmod`
  - `omap2xxx_wd_timer2_hwmod`
  - `omap2xxx_uart1_hwmod`, `omap2xxx_uart2_hwmod`, `omap2xxx_uart3_hwmod`
  - DSS blocks `omap2xxx_dss_core_hwmod`, `omap2xxx_dss_dispc_hwmod`, `omap2xxx_dss_rfbi_hwmod`, `omap2xxx_dss_venc_hwmod`
  - `omap2xxx_gpio1_hwmod` through `omap2xxx_gpio4_hwmod`
  - `omap2xxx_mcspi1_hwmod`, `omap2xxx_mcspi2_hwmod`, `omap2xxx_gpmc_hwmod`, `omap2xxx_rng_hwmod`, `omap2xxx_sham_hwmod`, `omap2xxx_aes_hwmod`
- Optional clock arrays support DSS-related modules.
- Flags like `HWMOD_SET_DEFAULT_CLOCKACT`, `HWMOD_CONTROL_OPT_CLKS_IN_RESET`, `HWMOD_NO_IDLEST`, `HWMOD_INIT_NO_RESET`, and debug UART/GPMC flags are embedded directly into module records.

## Control flow
- This file is declarative and has no local init routine. Control flow comes from downstream SoC files that reference these hwmods in their OCP interface arrays.
- Once a SoC-specific registration array includes these modules, the hwmod core registers them, resolves clocks, and later applies class-specific sysconfig and reset behavior during setup.
- Shared flags influence core transitions:
  - timers request default clockactivity programming;
  - watchdog modules install pre-shutdown/reset callbacks;
  - GPIO modules request optional clocks during reset;
  - GPMC and RNG adjust reset/idle behavior with special flags.

## Dependencies
- Depends on `omap_hwmod.h`, shared class exports from `omap_hwmod_common_data.h`, and register constants from `cm-regbits-24xx.h` and `prm-regbits-24xx.h`.
- Uses `wd_timer.h` for watchdog callbacks.
- Includes `linux/types.h` for basic type definitions.

## Integration points
- OMAP2420 and OMAP2430 files treat these hwmods as the shared base inventory and wire them into their SoC-specific topologies via `omap_hwmod_ocp_if` arrays.
- The hwmod core consumes each module’s class sysconfig metadata, clock names, PRCM offsets, and reset hooks to implement boot-time reset and PM transitions.
- Debug-related macros from `omap_hwmod.h` can dynamically alter UART or GPMC boot behavior without changing these struct initializers.

## Risks
- The file contains platform-specific workarounds encoded as flags, especially `HWMOD_INIT_NO_RESET` for RNG after documented aborts on first SYSSTATUS read, and GPMC reset skipping under debug config. Those are easy to break if refactored into generic logic.
- `HWMOD_NO_IDLEST` on fabric and some DSS blocks means the core cannot rely on standard idle-status checks for those modules.
- Because these modules are shared across multiple SoCs, a single change can affect both OMAP2420 and OMAP2430 paths.

## Test/build signals
- Build signal: common hwmod symbols from this file must resolve for both 2420 and 2430 data files.
- Runtime signal: timers, UARTs, GPIOs, GPMC, DSS, and security engines should register and reset consistently across OMAP2xxx boards; issues here typically surface broadly.
- No dedicated tests are defined; verification is by successful kernel build plus real boot/runtime coverage on OMAP2xxx systems.

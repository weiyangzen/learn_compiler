# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-ufs.c

## Purpose

This file implements the Qualcomm QMP UFS PHY platform driver. It maps SoC-specific QSERDES, TX, RX, PCS, and optional secondary-lane blocks, applies register initialization tables for supported Qualcomm platforms, exposes the PHY through the Linux generic PHY framework, and provides UFS gear/series-specific calibration overlays.

## Important APIs/Data Structures

- `struct qmp_phy_init_tbl` is consumed from the shared QMP headers through `qmp_configure()` and `qmp_configure_lane()`. The file defines many static init-table arrays for SERDES, TX, RX, PCS, HS Series B, HS-G4, and HS-G5 programming.
- `enum qphy_reg_layout` abstracts PCS register roles such as `QPHY_SW_RESET`, `QPHY_START_CTRL`, `QPHY_PCS_READY_STATUS`, and `QPHY_PCS_POWER_DOWN_CONTROL`; `ufsphy_v2_regs_layout` through `ufsphy_v6_regs_layout` bind those roles to per-generation offsets.
- `struct qmp_ufs_offsets` describes flat memory-map offsets for SERDES, PCS, TX/RX lane 1, and TX/RX lane 2. `qmp_ufs_offsets` and `qmp_ufs_offsets_v6` cover older and newer layouts.
- `struct qmp_phy_cfg_tbls` groups one set of SERDES/TX/RX/PCS tables and records the maximum UFS gear for overlay matching.
- `struct qmp_phy_cfg` is the per-compatible configuration object: lane count, offsets, maximum supported gear, base tables, HS-B table, gear overlays, regulator list, register layout, and `no_pcs_sw_reset`.
- `struct qmp_ufs` is runtime state: device, selected config, mapped register bases, bulk clocks, regulators, optional UFS reset, `struct phy`, and current UFS mode/submode.
- PHY entry points are `qmp_ufs_phy_init()`, `qmp_ufs_power_on()`, `qmp_ufs_phy_calibrate()`, `qmp_ufs_power_off()`, and `qmp_ufs_set_mode()` via `qcom_qmp_ufs_phy_ops`.

## Control Flow

- `qmp_ufs_probe()` allocates `struct qmp_ufs`, fetches match data from `qmp_ufs_of_match_table`, initializes clocks and regulators, parses either legacy child-node mappings or a flat resource, registers UFS symbol clocks, creates the PHY, stores driver data, and registers the OF PHY provider.
- `qmp_ufs_parse_dt()` maps one base resource and derives all register blocks from `cfg->offsets`; `qmp_ufs_parse_dt_legacy()` maps separate child resources for TX, RX, PCS, optional second lane, and optional `pcs_misc`.
- `qmp_ufs_set_mode()` validates the requested UFS submode against `cfg->max_supported_gear`, rejects zero, and records the selected mode/submode for later calibration.
- `qmp_ufs_power_on()` enables regulators and clocks, then sets `SW_PWRDN` in the PCS power-down-control register to bring the PHY out of power-down.
- `qmp_ufs_phy_calibrate()` asserts the UFS reset, programs base tables, applies the best matching gear overlay, optionally applies HS Series B tables, deasserts reset, clears PCS software reset when present, starts SERDES, and polls `QPHY_PCS_READY_STATUS` for `PCS_READY`.
- `qmp_ufs_power_off()` clears `SW_PWRDN`, disables clocks, and disables regulators.
- `qmp_ufs_phy_init()` only performs late reset lookup for configurations with `no_pcs_sw_reset`, avoiding a circular dependency where UFS needs the PHY and the PHY needs the UFS reset line.

## Dependencies

- Linux kernel subsystems: platform driver, OF matching/address parsing, generic PHY, clock framework, reset controller API, regulator consumer API, MMIO helpers, and `readl_poll_timeout()`.
- UFS definitions from `<ufs/unipro.h>` provide gear constants such as `UFS_HS_G3`, `UFS_HS_G4`, and `UFS_HS_G5`.
- Shared Qualcomm QMP infrastructure comes from `phy-qcom-qmp-common.h`, `phy-qcom-qmp.h`, UFS PCS headers, and UFS QSERDES TX/RX headers.
- Hardware configuration depends on Device Tree compatibles and resources matching the selected `struct qmp_phy_cfg`.

## Integration Points

- Consumers bind through Device Tree and the generic PHY provider registered with `of_phy_simple_xlate`.
- The UFS host controller is expected to call generic PHY operations, including `set_mode()` with the negotiated UFS gear before `calibrate()`.
- Clock consumers can use the three fixed-rate symbol clocks registered by `qmp_ufs_register_clocks()`: `rx_symbol_0`, `rx_symbol_1`, and `tx_symbol_0`.
- Device Tree compatibility strings select platform configs for Qualcomm SoCs including `milos`, `msm8996`, `sa8775p`, `sc7280`, `sc8280xp`, `sdm845`, `sm6115`, `sm7150`, `sm8150`, `sm8250`, `sm8350`, `sm8450`, `sm8475`, `sm8550`, `sm8650`, and `sm8750`.

## Risks

- Register tables are hardware-timing sensitive. A wrong offset, missing gear overlay, or incorrect register-layout array can produce silent link training failures.
- `qmp_ufs_get_gear_overlay()` falls back to the lowest available overlay when there is no direct match; adding tables with incorrect `max_gear` values can apply the wrong tuning.
- Legacy and flat Device Tree bindings map resources differently, so changing offsets or child-resource order can break existing boards.
- The late UFS reset lookup is deliberate for `no_pcs_sw_reset` platforms; moving it back into probe can reintroduce reset/PHY circular dependencies.
- `qmp_ufs_set_mode()` requires a nonzero submode. Callers that omit gear setup will fail before calibration.

## Test/Build Signals

- Build signal: the file registers `qcom-qmp-ufs-phy` through `module_platform_driver()` and depends on all referenced QMP register macros being available.
- Probe signal: successful logs are quiet; failures report missing match data, failed resource mapping, regulator/clock acquisition errors, clock-provider registration errors, or PHY creation failure.
- Runtime signal: `qmp_ufs_phy_calibrate()` returning success means the PHY reached `PCS_READY` before `PHY_INIT_COMPLETE_TIMEOUT`.
- Failure signal: invalid UFS gear reports `Invalid PHY submode`, and initialization timeout reports `phy initialization timed-out`.

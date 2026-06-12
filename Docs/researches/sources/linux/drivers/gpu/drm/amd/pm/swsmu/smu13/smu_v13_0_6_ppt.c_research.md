# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.c

## Purpose

This file implements the SMU powerplay table backend for SMU 13.0.6-family hardware, including variants handled through the same path such as 13.0.12 and 13.0.14. It binds the generic AMDGPU SWSMU framework to firmware messages, DPM tables, metrics tables, PM policies, I2C-over-SMU, thermal throttling interrupts, reset operations, power limits, XCP partition metrics, and RAS MCA/ACA services.

The public entry point is `smu_v13_0_6_set_ppt_funcs()`. It installs the 13.0.6 `pptable_funcs`, selects message and feature maps, registers MCA/ACA SMU callbacks, initializes message control through common SMU 13.0 code, and selects special temperature helpers for MP1 13.0.12.

## Important APIs and Data Structures

- `smu_v13_0_6_ppt_funcs`: the main `struct pptable_funcs` table. It covers allowed features, DPM table setup, UMD p-state population, clock sysfs output, sensor reads, performance levels, power limits, firmware/table lifecycle, IRQ registration, thermal alert, metrics, reset operations, SMU I2C, bad-page/RMA messages, SDMA/VCN reset, RAS message forwarding, and RAS driver discovery.
- `smu_v13_0_6_message_map`: maps common `SMU_MSG_*` operations to 13.0.6 `PPSMC_MSG_*` commands. It includes metrics export, DPM min/max operations, PPT limits, deterministic performance mode, GFX reset, RAS MCA bank queries/dumps, PLPD and throttling policy, static metrics, and engine reset messages.
- `smu_v13_0_6_clk_map`, `smu_v13_0_6_feature_mask_map`, and `smu_v13_0_6_table_map`: common-to-ASIC mappings for clocks, firmware feature bits, and firmware tables.
- `struct PPTable_t`: driver-owned summary of limits and frequency tables built from firmware metrics/static metrics. It stores socket and node power limits, max/min GFXCLK, four-entry clock tables for FCLK/UCLK/SOCCLK/VCLK/DCLK/LCLK, serial number, fast PPT values, and an `Init` flag.
- `enum smu_v13_0_6_caps`: private capability bits stored in `struct smu_13_0_dpm_context::caps`, used to gate firmware-version-dependent behavior such as DPM, PM policy, per-instance metrics, CTF limits, resets, static metrics, PLDM version, board voltage, fast PPT, NPM/system-power metrics, and RAS EEPROM.
- Metrics table types `MetricsTableV0_t`, `MetricsTableV1_t`, `MetricsTableV2_t`, `StaticMetricsTable_t`, and generated software metrics classes declared through the header macros.
- `struct smu_v13_0_6_dpm_map`: local helper tying a `smu_clk_type`, feature bit, destination DPM table, and source frequency table together during DPM table setup.
- `struct mca_bank_ipid` and `struct mca_ras_info`: local RAS decoding structures used to map MCA IPIDs and RAS blocks to error-count and bank-validation routines.
- `smu_v13_0_6_mca_smu_funcs` and `smu_v13_0_6_aca_smu_funcs`: callback tables registered with AMDGPU MCA/ACA layers.

## Control Flow

Firmware and capability setup starts in `smu_v13_0_6_check_fw_version()`, which delegates version checking to `smu_cmn_check_fw_version()` and then initializes private caps. `smu_v13_0_x_init_caps()` selects variant-specific capability initialization for MP1 13.0.12, 13.0.14, or the default 13.0.6 path. Cap logic is heavily firmware-version dependent and can enable or clear DPM, PM policy, PCIe metrics, per-instance metrics, reset support, static metrics, board voltage, PLDM version, and other features.

Microcode setup is handled by `smu_v13_0_6_init_microcode()`. It skips P2S table loading for SR-IOV VFs and MP1 13.0.12. Otherwise it requests the IP-version-specific SMU firmware binary, scans firmware pptable entries for a P2S table ID selected by APU/dGPU/device variant, and registers that table as `AMDGPU_UCODE_ID_P2S_TABLE` when found.

SMU table setup flows through `smu_v13_0_6_init_smc_tables()`, which calls `smu_v13_0_6_tables_init()` and `smu_v13_0_6_allocate_dpm_context()`. Table initialization declares PM status log, metrics, I2C command, and PMFW system metrics tables, allocates the cached metrics buffer and driver `PPTable_t`, initializes the software GPU metrics driver table, and delegates extra table setup to 13.0.12 helpers when appropriate. DPM context allocation creates `struct smu_13_0_dpm_context` plus policy storage, adds a SOC p-state policy for non-APUs, and always adds an XGMI PLPD policy.

Metrics refresh is centralized in `smu_v13_0_6_get_metrics_table()`. It sends `SMU_MSG_GetMetricsTable` when bypassing cache or when the one-millisecond cache expires, invalidates HDP, copies the firmware table from the driver table buffer into `smu_table->metrics_table`, and optionally copies it to the caller. `smu_v13_0_6_get_pm_metrics()` wraps raw metrics with an `amdgpu_pm_metrics` common header. `smu_v13_0_6_get_smu_metrics_data()` converts selected metrics members into sensor values, with a 13.0.12 static-metrics delegation path.

Driver PPT setup is performed by `smu_v13_0_6_setup_driver_pptable()`. For 13.0.12 with static metrics it delegates to `smu_v13_0_12_setup_driver_pptable()`. Otherwise, on the first run it polls metrics until `AccumulationCounter` is nonzero, queries the metrics table version, extracts power and clock limits, XGMI speed/width, frequency tables, and serial numbers, stores UIDs for SOC/AID/XCD, optionally fills static metrics, and then updates caps such as fast PPT availability.

DPM setup uses `smu_v13_0_6_set_default_dpm_table()`. It first ensures the driver PPT is initialized, disables unsupported SOC PM policy when needed, initializes policy state, builds a fine-grained GFX table from firmware min/max when GFX DPM is enabled, and fills SOC/UCLK/FCLK/VCLK/DCLK DPM tables using `PPTable_t` frequency tables and firmware-reported DPM level counts. `smu_v13_0_6_populate_umd_state_clk()` then derives UMD min/standard/peak clock states from those DPM tables.

Clock control and overdrive are split across several functions. `smu_v13_0_6_emit_clk_levels()` prints OD and DPM clock state, guarding against RAS interrupts. `smu_v13_0_6_force_clk_levels()` supports SCLK masks and uploads soft min/max through `smu_v13_0_6_upload_dpm_level()`. `smu_v13_0_6_set_performance_level()` supports AUTO, MANUAL, and performance determinism transitions, resetting custom levels when returning to AUTO. `smu_v13_0_6_set_soft_freq_limited_range()` implements manual GFX/UCLK/FCLK limit changes and determinism enablement. `smu_v13_0_6_usr_edit_dpm_table()` stages and commits OD changes for SCLK, MCLK max, and FCLK max.

Power-limit control uses `smu_v13_0_6_get_power_limit()` for regular PPT limit reporting and `smu_v13_0_6_set_power_limit()` / `smu_v13_0_6_get_ppt_limit()` for fast PPT support when the cap and `PPTable_t` limits allow it. Non-fast PPT writes fall back to the common SMU 13.0 setter.

Interrupt flow is registered by `smu_v13_0_6_register_irq_handler()`. The IRQ source handles MP1 `IH_INTERRUPT_ID_TO_DRIVER`, acknowledges the SW interrupt register, and for thermal throttling context IDs increments `smu->throttle_int_counter`, stores a throttle status from the interrupt payload, and schedules throttling log work when logging is enabled and rate-limited. `smu_v13_0_6_log_thermal_throttling_event()` decodes that status into labels and forwards an SMI throttle event to KFD.

SMU I2C support registers multiple adapters in `smu_v13_0_6_i2c_control_init()`. Transfers are converted into `SwI2cRequest_t` commands, copied into the SMU I2C table, flushed through HDP, and executed by `SMU_MSG_RequestI2cTransaction`, with one retry on failure. Read data is copied back from the shared table buffer.

Reset and error-service flows include mode1, mode2, link reset, SDMA reset, VCN reset, bad HBM page notification, RMA reason notification, and RAS message forwarding. Mode2 reset uses the locked async message path, waits, restores PCI config state, and waits for firmware response. Mode1 encodes fatal RAS status in the reset parameter. Link reset uses reset mode 4 and is supported only for selected PCI device variants.

RAS MCA/ACA support queries valid bank counts, dumps bank registers by DW offset, decodes IPIDs, validates banks for RAS blocks, parses error counts for UMC/GFX/SDMA/MMHUB/XGMI/VCN/JPEG, and exposes those operations through `amdgpu_mca_smu_init_funcs()` and `amdgpu_aca_set_smu_funcs()`.

## Dependencies

- Generic AMDGPU/SMU headers and helpers: `amdgpu.h`, `amdgpu_smu.h`, `smu_v13_0.h`, `smu_cmn.h`, `soc15_common.h`, `power_state.h`.
- Firmware interface headers: `smu_v13_0_6_pmfw.h`, `smu13_driver_if_v13_0_6.h`, and `smu_v13_0_6_ppsmc.h`.
- Register headers for NBIO, THM, MP 13.0.6, and MCMP1 fields used in PCIe, thermal, interrupt, and MCA decoding paths.
- Firmware loading helpers from the AMDGPU ucode path and Linux firmware APIs.
- XGMI helpers for link speed/width, link status, and external link numbering.
- RAS, MCA, ACA, and UMC helpers for error decoding and ECC status updates.
- Linux PCI, I2C, mutex, memory allocation, atomic, workqueue, time, and device logging facilities.
- 13.0.12 external helpers and maps declared in the matching header for metrics, table lifecycle, message/feature maps, temperature funcs, and RAS driver integration.

## Integration Points

- The SMU core uses `smu_v13_0_6_set_ppt_funcs()` to bind this backend into `struct smu_context`.
- `smu_v13_0_init_msg_ctl()` receives either the default 13.0.6 message map or the 13.0.12 message map, depending on MP1 IP version.
- The common DPM and sysfs layers call `set_default_dpm_table`, `populate_umd_state_clk`, `emit_clk_levels`, `force_clk_levels`, `set_soft_freq_limited_range`, and `od_edit_dpm_table`.
- Sensor and metrics consumers call `read_sensor`, `get_gpu_metrics`, `get_pm_metrics`, and `get_xcp_metrics`.
- Power management policy integration is through `smu_dpm->dpm_policies`, with callbacks for SOC p-state and XGMI PLPD policy selection.
- Interrupt integration goes through `amdgpu_irq_add_id()` for MP1-to-driver interrupts and a scheduled thermal throttling log work item.
- I2C integration exposes SMU-backed adapters and assigns bus 0 as the RAS and FRU EEPROM bus.
- RAS integration includes `ras_send_msg`, HBM bad-page/RMA notifications, MCA/ACA callback registration, and 13.0.12 RAS driver discovery.
- Reset capability integration sets feature caps in `post_init` for link reset, SDMA reset, and VCN reset when supported.

## Risks

- Capability decisions are tied to exact firmware version thresholds and product-generation bits. Incorrect thresholds can expose unsupported SMC messages or hide working features.
- Metrics handling spans three table versions and variant-specific static-metrics delegation. Field-selection macros can read incompatible layouts if the version heuristic or firmware-reported table version is wrong.
- `smu_v13_0_6_setup_driver_pptable()` waits for `AccumulationCounter` with a fixed retry loop. Firmware that delays metrics longer than expected causes `-ETIME` and prevents DPM table setup.
- DPM tables are partly populated from the driver `PPTable_t` and partly queried from firmware. A mismatch between level counts and fixed four-entry frequency arrays can lead to invalid clock reporting or bounds decisions.
- Several paths return success while effectively doing nothing in SR-IOV VF, APU, disabled-DPM, or unsupported-cap states. Callers need to distinguish intentional no-op from feature success.
- I2C transfer construction assumes all messages share the first address and fit `MAX_SW_I2C_COMMANDS`; adapter quirks enforce most limits, but unexpected message layouts can still fail at firmware transaction time.
- Mode2 reset manually restores PCI configuration to work around switch behavior. This is platform-sensitive and must remain synchronized with PCI/AMDGPU reset expectations.
- RAS bank validation relies on hard-coded IPID values, error-code arrays, and capability-dependent syndrome decoding. New firmware MCA/ACA encodings can produce false positives or missed errors.
- Thermal throttling status from interrupts is rate-limited and stored atomically; rapid changes may be compressed in logs and user-visible telemetry.

## Test/Build Signals

- Build coverage requires all included firmware-interface, register, RAS/MCA/ACA, XGMI, and 13.0.12 symbols to resolve, including less common messages such as static metrics, fast PPT, SDMA/VCN reset, and MCA dump commands.
- Firmware bring-up signals include successful firmware version check, capability initialization, optional P2S table discovery, table initialization, driver table location setup, and metrics table retrieval.
- DPM validation should cover default DPM table creation, UMD p-state population, clock sysfs output for GFX/UCLK/SOC/FCLK/VCLK/DCLK, SCLK forcing, manual OD commit/restore, and determinism mode.
- Metrics validation should cover raw PM metrics, software GPU metrics, XCP metrics, per-instance metrics, PCIe metrics fallback, XGMI link metrics, and 13.0.12 static-metrics delegation.
- Sensor tests should cover GPU/memory load, input power, hotspot/memory temperature, GFX MCLK/SCLK, VDDGFX, board voltage when supported, node/system power metrics, and unsupported sensor returns.
- Power-limit tests should cover regular PPT, fast PPT get/set, min/max/default/current levels, and cap-disabled behavior.
- IRQ tests should confirm MP1 interrupt registration, enable/disable register writes, thermal throttling interrupt acknowledgement, counter increment, log scheduling, and KFD SMI throttle event emission.
- I2C tests should exercise write, read, combined write/read, STOP handling, retry behavior, and EEPROM bus assignment.
- Reset/RAS tests should cover mode1, mode2, link reset support by device variant, SDMA/VCN reset caps, bad HBM page count messaging, RMA reason messaging, MCA/ACA valid count, bank dumps, and RAS block error count parsing.

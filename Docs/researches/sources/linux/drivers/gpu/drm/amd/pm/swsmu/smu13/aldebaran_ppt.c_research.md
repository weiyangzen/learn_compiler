# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.c

## Purpose
`aldebaran_ppt.c` implements the Aldebaran SMU13 PPT backend for AMDGPU power management. It maps generic SMU concepts to Aldebaran firmware IDs and supplies callbacks for PPT setup, DPM tables, power and clock limits, metrics, thermal policy, XGMI policy, determinism, reset handling, I2C-over-SMU, ECC/RAS integration, HBM bad-page notifications, and GPU metrics export.

## Important APIs/Data Structures
- `aldebaran_message_map`, `aldebaran_clk_map`, `aldebaran_feature_mask_map`, `aldebaran_table_map`, and `aldebaran_throttler_map` define the firmware contract exposed through common SMU helpers.
- `aldebaran_ppt_funcs` is the exported callback table installed by `aldebaran_set_ppt_funcs`.
- Table initialization creates PPTABLE, PMSTATUSLOG, SMU_METRICS, I2C_COMMANDS, and ECCINFO tables, plus cached GPU metrics and ECC storage.
- DPM state uses `struct smu_13_0_dpm_context`, `struct smu_dpm_table`, `PPTable_t`, and `struct smu_umd_pstate_table`.
- RAS/ECC paths use `EccInfoTable_t`, `struct umc_ecc_info`, firmware version gates for ECC table versions, and messages for bad HBM pages/channels.

## Control Flow
`aldebaran_set_ppt_funcs` installs callbacks, clock/feature/table maps, the Aldebaran SMU13 driver interface version, and SMU13 message control. Initialization allocates Aldebaran tables and DPM policy context, including an XGMI PLPD policy, then delegates common SMU13 table setup. PPT setup forces VBIOS PPT selection, copies the SMC PPT into the driver table, appends SMC DPM info from AtomBIOS revision 4.10 when available, and records thermal-controller type.

DPM setup populates SOC, GFX, UCLK, and FCLK tables from firmware or boot values, with GFX treated as fine-grained using PPT min/max. Sensor, sysfs clock, and GPU metrics calls refresh SMU metrics and map clock, activity, power, thermal, throttling, PCIe, HBM, timestamp, and unique-ID fields into common output structures. Power and reset paths enforce primary-die restrictions where firmware data or commands are only valid on the primary die.

## Dependencies
This file depends on SMU13 common helpers, Aldebaran firmware interface headers, AtomBIOS power tables, AMDGPU XGMI and RAS helpers, NBIO/THM/MP register definitions, Linux I2C core APIs, PCI state restore helpers, and `smu_cmn`. It also relies on SMUIO socket/die identification for primary-die filtering and on firmware version numbers for ECC, bad-channel info, board power calibration, and reset command support.

## Integration Points
The common SMU framework enters through `aldebaran_set_ppt_funcs` and calls `aldebaran_ppt_funcs` for firmware lifecycle, PPT setup/write, DPM population, clock forcing, power limits, thermal alerts, XGMI pstate, IRQ registration, Baco support reporting, GPU metrics, reset modes, MP1 unload state, I2C init/fini, ECC export, and HBM bad-page/bad-channel notifications. RAS EEPROM and FRU EEPROM access integrate through the SMU-backed I2C adapter installed in `aldebaran_i2c_control_init`.

## Risks
- Primary-die filtering is critical: power, energy, board calibration, and power-limit writes are only valid on the primary die, and secondary dies intentionally report zeros or reject writes.
- Many capabilities are firmware-version gated; using the wrong threshold can send unsupported reset, ECC, bad-channel, or calibration messages.
- I2C transfers are serialized through `adev->pm.mutex` and the shared driver table; incorrect command construction or missing DPM enablement can break RAS/FRU EEPROM access.
- Determinism and manual overdrive both reuse GFX soft frequency limits but have different validation rules, so mode transitions must reset custom levels correctly.
- Mode2 reset uses asynchronous messaging, PCI config restore, and response polling, making timeout and partial-reset behavior a sensitive area.

## Test/Build Signals
Build signals include successful compilation with SMU13, Aldebaran, RAS, and I2C dependencies. Runtime signals include PPT setup and DPM table population, valid GPU metrics v1.3 output, thermal range values derived from PPT limits, functioning sysfs clock levels for GFX/UCLK/SOC/FCLK/VCN, successful I2C adapter registration for RAS/FRU EEPROM, ECC info export on supported firmware, correct primary/secondary die power reporting, and successful mode1/mode2 reset paths on supported firmware.

# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c

## Purpose

`ci_smumgr.c` implements the CI-family PowerPlay SMU manager. It provides the `ci_smu_funcs` callback table used by generic SMU manager wrappers and owns firmware upload, SMC SRAM access, firmware-header parsing, SMC DPM table construction, PowerTune fuse programming, fan table setup, memory-controller register table conversion, runtime DPM profile updates, UVD/VCE SMC table updates, and SMC stop/reset for CI-era hardware.

The file is hardware-facing code. It reads and writes CGS/MMIO/SMC indirect registers, calls AtomBIOS helpers for PLL and memory timing parameters, converts host values into SMC endian format, and sends PPSMC messages through the generic SMU wrapper layer.

## Important APIs and Data Structures

The exported integration point is:

- `const struct pp_smumgr_func ci_smu_funcs`, with callbacks for init/fini, message send, firmware header processing, SMC table initialization, SCLK threshold update, fan table setup, graphics/memory level population, macro/offset lookup, MC register table initialization, DPM-running query, profile update, UVD/VCE table update, and SMC stop.

Important local constants include:

- `SMC_RAM_END` set to `0x40000`, used as the SRAM bounds limit.
- `CISLAND_MINIMUM_ENGINE_CLOCK` and `CISLAND_MAX_DEEPSLEEP_DIVIDER_ID`, used for SCLK deep-sleep divider selection.
- MC arbitration frequency constants `MC_CG_ARB_FREQ_F0` through `F3`.

Important data structures are declared in `ci_smumgr.h` and used here:

- `struct ci_smumgr` as the SMU backend object.
- `struct ci_pt_defaults` selected by PCI device ID to seed PowerTune defaults.
- `SMU7_Discrete_DpmTable`, `SMU7_Discrete_PmFuses`, `SMU7_Discrete_MCRegisters`, and related SMU7 discrete firmware table structures.

Important helper groups:

- SMC SRAM and mailbox access: `ci_set_smc_sram_address()`, `ci_copy_bytes_to_smc()`, `ci_read_smc_sram_dword()`, `ci_send_msg_to_smc()`, and `ci_send_msg_to_smc_with_parameter()`.
- Firmware lifecycle: `ci_load_smc_ucode()`, `ci_upload_firmware()`, `ci_process_firmware_header()`, `ci_start_smc()`, `ci_stop_smc()`.
- DPM table population: graphics, memory, link, ACPI, UVD, VCE, ACP, ULV, boot level, voltage tables, BAPM/PowerTune, VR/SVI2 config, and memory timing tables.
- MC register processing: AtomBIOS table copy, S0 low-power register mapping, special register expansion, valid-flag calculation, SMC conversion, and upload.

## Control Flow

Initialization begins with `ci_smu_init()`, which allocates `struct ci_smumgr` and stores it in `hwmgr->smu_backend`. `ci_process_firmware_header()` uploads firmware if SMC RAM is not already running, then reads firmware-header offsets for the DPM table, soft registers, MC register table, fan table, MC arbitration timing table, and firmware version.

`ci_upload_firmware()` waits for boot sequencing, enables the prefetcher, holds SMC clock/reset, and calls `ci_load_smc_ucode()`. The ucode loader gets firmware info through CGS, records kicker/version fields on `hwmgr`, validates the image against `SMC_RAM_END`, then writes big-endian dwords into SMC SRAM.

`ci_init_smc_table()` is the main bring-up path. It selects PowerTune defaults, clears the local DPM table, builds voltage tables, sets system flags, populates ULV if supported, fills graphics, memory, link, ACPI, VCE, ACP, UVD, boot, initial-state, and BAPM fields, sets intervals and thermal/voltage limits, configures PCIe boot link and VR/SVI2 settings, resolves VR-hot GPIO, converts fields to SMC endian, uploads the DPM table into SMC SRAM, uploads MC register tables, programs PM fuses, and finally starts the SMC.

Graphics DPM levels are built by deriving SPLL parameters from AtomBIOS, looking up VDDC dependencies, applying phase-shedding and profile hysteresis/activity settings, assigning deep-sleep dividers and display watermarks, converting to SMC endian, and copying the level array into SMC SRAM.

Memory DPM levels are built from MCLK dependency tables. The code looks up VDDC/VDDCI/MVDD, applies phase shedding, chooses strobe/EDC settings, derives MPLL parameters from AtomBIOS, handles GDDR5 versus DDR3 ratio logic, applies special workarounds, converts values, and uploads the memory level array.

Runtime updates include `ci_update_dpm_settings()`, which freezes SCLK/MCLK DPM levels, edits activity and hysteresis fields in cached SMC table entries, writes partial dword updates into SMC SRAM, and unfreezes DPM. `ci_update_uvd_smc_table()` and `ci_update_vce_smc_table()` compute enabled masks from dependency table voltages and AC/DC limits, then send the corresponding PPSMC mask messages.

Shutdown uses `ci_stop_smc()` to reset the SMC and disable its clock.

## Dependencies

The file depends on:

- Generic SMU manager declarations from `smumgr.h` and CI-private definitions from `ci_smumgr.h`.
- PPSMC message IDs from `ppsmc.h`.
- SMU7 hardware-manager state from `smu7_hwmgr.h`.
- Register access and bitfield helpers from CGS/PHM macros and hardware register headers.
- AtomBIOS helpers such as `atomctrl_get_engine_pll_dividers_vi()`, `atomctrl_get_memory_pll_dividers_si()`, `atomctrl_get_dfs_pll_dividers_vi()`, `atomctrl_initialize_mc_reg_table()`, `atomctrl_set_engine_dram_timings_rv770()`, and GPIO/pin lookup helpers.
- PowerPlay dynamic-state tables on `hwmgr->dyn_state`, including SCLK/MCLK voltage dependencies, CAC leakage, UVD/VCE/ACP dependencies, phase-shedding limits, power/thermal tables, and display config.
- SMU7 discrete firmware structures and endian conversion helpers.

## Integration Points

The `ci_smu_funcs` table integrates this implementation with the generic PowerPlay SMU manager dispatch layer.

Firmware integration happens through SMC SRAM offsets read from `SMU7_Firmware_Header`, table uploads to those offsets, and mailbox messages sent through `mmSMC_MESSAGE_0`, `mmSMC_MSG_ARG_0`, and `mmSMC_RESP_0`.

Hardware-manager integration is through `struct smu7_hwmgr`: this file consumes DPM tables, voltage tables, profile settings, thermal settings, boot state, display state, and update flags prepared by the SMU7 hardware manager.

AtomBIOS integration supplies PLL dividers, memory timing tables, MC register tables, and GPIO assignments. Thermal integration occurs through `ci_thermal_setup_fan_table()`, which converts fan-control parameters into `SMU7_Discrete_FanTable` and uploads it to the firmware-provided fan table address.

UVD and VCE integration occurs through `ci_update_smc_table()`, which selects block-specific update routines based on `enum SMU_TABLE`.

## Risks

SMC SRAM writes are address-sensitive. `ci_copy_bytes_to_smc()` validates alignment and limit bounds, but callers must use firmware-header offsets only after successful processing and must calculate partial-field offsets correctly.

Endianness conversion is pervasive. Missing or double conversion of SMC table fields can create hard-to-debug firmware behavior because table bytes still upload successfully.

Many table population paths assume dependency tables exist and have aligned counts. The code has assertions for several cases, but malformed VBIOS/PowerPlay tables can still produce fallback behavior or late failures.

The firmware bring-up sequence has strict ordering: firmware upload, header offset discovery, table population, MC register upload, PM fuse upload, and SMC start. Reordering can make firmware consume incomplete tables.

Device-ID default selection falls back to Bonaire defaults. Unsupported or newly added device IDs may run with conservative but inaccurate PowerTune/BAPM values.

Runtime profile updates patch fields inside 32-bit SMC SRAM dwords. Incorrect offset math or structure layout drift can update adjacent fields.

Several functions return `0` after logging SMC response failures, notably `ci_send_msg_to_smc()`. Callers relying only on the return value may miss firmware rejection unless they inspect logs or response values elsewhere.

## Test and Build Signals

Build validation should catch missing register names, structure fields, callback signatures, and AtomBIOS helper prototypes.

Runtime bring-up signals include successful firmware upload or detection of already running SMC RAM, valid firmware-header offsets, successful DPM table upload, successful MC register table initialization, successful PM fuse upload, and SMC interrupt-enabled flag assertion after `ci_start_smc()`.

Functional validation should cover graphics and memory DPM transitions, UVD/VCE mask updates, fan table upload, SCLK threshold update, profile-mode hysteresis/activity updates, SMC stop/reset, GDDR5 and DDR3 memory paths, and boards with different CI/Hawaii/Bonaire/Saturn PCI IDs.

Negative tests should exercise missing dependency tables, oversized firmware images, non-divisible firmware sizes, invalid MC register table counts, absent fan table address, no-fan boards, unsupported voltage-control modes, and SMC mailbox response failures.

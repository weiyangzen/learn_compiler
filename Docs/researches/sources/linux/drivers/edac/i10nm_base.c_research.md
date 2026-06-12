# Research: sources/linux/drivers/edac/i10nm_base.c

## Purpose
This is the common EDAC memory-controller driver for Intel 10nm server families covered by the Skylake-X derived EDAC framework, including Ice Lake Xeon, Sapphire Rapids, Emerald Rapids, and Granite Rapids variants. It discovers socket and memory-controller MMIO resources, configures retry read error logging support, optionally decodes machine-check records directly from MCA banks, and registers each present DDR or HBM IMC with the shared SKX EDAC infrastructure.

## Important APIs/Data Structures
- Global configuration objects: `i10nm_cfg0`, `i10nm_cfg1`, `spr_cfg`, `gnr_cfg`, selected through `i10nm_cpuids`.
- RRL configuration tables: `icx_reg_rrl_ddr`, `spr_reg_rrl_ddr`, `spr_reg_rrl_hbm_*`, `gnr_reg_rrl_ddr`.
- Discovery and decode helpers: `i10nm_get_imc_num()`, `i10nm_check_2lm()`, `i10nm_mc_decode_available()`, `i10nm_mc_decode()`, `i10nm_get_ddr_munits()`, `i10nm_get_hbm_munits()`, `i10nm_get_dimm_config()`.
- Logging control: `enable_retry_rd_err_log()`, `show_retry_rd_err_log()`, `set_decoding_via_mca()`.
- Module lifecycle: `i10nm_init()` and `i10nm_exit()`.

## Control Flow
Init first rejects environments already owned by GHES, another EDAC owner, or a hypervisor. It matches the current CPU, installs the selected `res_config`, derives TOLM/TOHM and all bus mappings through the shared SKX helpers, and may dynamically adjust Granite Rapids IMC count based on runtime PCI capability data. It then checks for 2LM mode, maps all DDR and optional HBM IMC MMIO windows, assigns per-IMC topology metadata, and registers each present IMC through `skx_register_mci()` using `i10nm_get_dimm_config()` to enumerate DIMMs and verify ECC per channel. Finally it acquires ADXL resources, initializes EDAC opstate/debug support, registers the MCE decode notifier, and optionally enables retry-read logging control. Exit reverses those steps and restores retry-read logging if Linux had taken control.

## Dependencies
- `skx_common.h` and its shared discovery, topology, decode, and registration helpers.
- x86 CPU ID matching, MCE notifier chain support, PCI config-space access, and MMIO mapping.
- EDAC core plus internal helpers from `edac_module.h`.

## Integration Points
- Extends the generic SKX EDAC framework to newer Intel server families.
- Connects MCE decoding to EDAC through `skx_mce_check_error` and optional custom decode callbacks.
- Shares decode ownership with GHES and refuses to load if GHES firmware-first handling is active.

## Risks
- This driver is heavily dependent on CPU-family-specific register layouts; a bad `res_config` or stepping assumption can mis-map hardware.
- Dynamic Granite Rapids IMC enumeration mutates configuration and rebuilds bus mappings, which is subtle stateful behavior.
- MCA direct decode is explicitly disabled for 2LM and certain DDRT cases, so coverage depends on platform mode.

## Test/Build Signals
- CPU match table and module parameters `decoding_via_mca` and `retry_rd_err_log` are the main build/runtime controls.
- Successful registration requires SKX resource discovery, MMIO mapping, and per-channel ECC checks.
- There are no unit tests; validation is operational through EDAC registration, MCE decoding, and optional retry-read log exposure.

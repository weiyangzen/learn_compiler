# Research: sources/linux/drivers/edac/skx_base.c

## Purpose
`skx_base.c` is the Skylake server-specific EDAC frontend for Intel Xeon memory controllers. It discovers the Skylake PCI functions that describe socket, memory controller, channel, and error-reporting topology; registers one EDAC memory controller per IMC; and supplies the hardware-specific address decode pipeline used when machine check exceptions report a memory error address.

## Important APIs/Data Structures
- `struct res_config skx_cfg` defines the Skylake resource layout: device IDs, bus-number register offset, and DDR topology counts.
- `struct munit` and `skx_all_munits[]` describe the PCI device inventory the driver expects per socket and per IMC.
- `get_all_munits()` walks Intel PCI devices, enables them, and stores the resulting `pci_dev` pointers into `struct skx_dev` and nested `struct skx_imc` / `struct skx_channel`.
- `skx_get_dimm_config()` reads MTR/MCMTR/AMAP registers, fills `dimm_info`, and tracks NVDIMM presence through `skx_get_nvdimm_info()`.
- The decode stages are `skx_sad_decode()`, `skx_tad_decode()`, `skx_rir_decode()`, and `skx_mad_decode()`, chained by `skx_decode()`.
- `skx_show_retry_rd_err_log()` augments EDAC reports with retry-read and corrected-error counter register dumps from error-channel devices.
- `skx_mce_dec` registers `skx_mce_check_error()` from the shared layer as the MCE decode callback.

## Control Flow
- `skx_init()` is the module entrypoint. It rejects GHES ownership, foreign EDAC ownership, and hypervisor environments, matches the CPU with `x86_match_cpu()`, loads TOLM/TOHM with `skx_get_hi_lo()`, and builds socket bus mappings with `skx_get_all_bus_mappings()`.
- It then iterates `skx_all_munits[]`, calling `get_all_munits()` to bind each required PCI function into the `skx_dev` graph and validate the expected per-socket counts.
- For each discovered socket, it reads a source ID with `skx_get_src_id()`, fills per-IMC metadata, and registers an EDAC `mem_ctl_info` through `skx_register_mci()`.
- After registration, it installs the decode callbacks with `skx_set_decode()`. If NVDIMMs are present and ADXL firmware translation is available, the driver prefers firmware-assisted decode; otherwise it keeps the native Skylake decode pipeline.
- Runtime MCE handling enters through the shared `skx_mce_check_error()`, which calls the decode function chosen here and uses this file’s retry-log helper when formatting the final EDAC event.
- `skx_exit()` unregisters the MCE callback, tears down debugfs and ADXL state, then delegates cleanup to `skx_remove()`.

## Dependencies
- Relies on Linux PCI enumeration and config-space access: `pci_get_device()`, `pci_enable_device()`, `pci_read_config_dword()`, `pci_dev_get()/put()`.
- Uses x86 machine-check and CPU matching infrastructure: `struct x86_cpu_id`, `mce_register_decode_chain()`, `ghes_get_devices()`, `cpu_feature_enabled()`.
- Depends heavily on symbols exported by `skx_common.c` and declarations in `skx_common.h`, especially `skx_get_all_bus_mappings()`, `skx_register_mci()`, `skx_get_dimm_info()`, `skx_get_nvdimm_info()`, `skx_get_src_id()`, `skx_remove()`, and `skx_mce_check_error()`.
- Integrates with the EDAC core through `edac_mc_alloc()`, `edac_mc_add_mc()`, and standard `dimm_info` population.

## Integration Points
- Supplies Skylake-specific decode behavior to the shared error path through `skx_set_decode(skx_decode, skx_show_retry_rd_err_log)`.
- Produces `mem_ctl_info` instances consumed by the EDAC core and exposed through sysfs/debugfs.
- Uses ADXL only as a fallback or override path when NVDIMM / firmware translation is needed.
- The optional debug facility created by `skx_setup_debug("skx_test")` injects synthetic decode requests by writing an address into EDAC debugfs.

## Risks
- Discovery is brittle by design: `skx_init()` expects exact counts for each required PCI device type, so BIOS hiding or SKU variation can cause probe failure.
- `get_all_munits()` treats mismatched `mcroute` values across SAD devices as fatal, which is correct for consistency but sensitive to firmware quirks.
- The native decode path is register-layout-specific and depends on several interleave modes; any undocumented hardware variation can misdecode row/bank/channel attribution.
- ECC enablement is enforced only after DIMM discovery per IMC; mixed or partially disabled configurations fail registration.
- NVDIMM handling can silently downgrade to DDR-only decode if ADXL support is absent, reducing location fidelity.

## Test/Build Signals
- Build-time identification is via `MODULE_DEVICE_TABLE(x86cpu, skx_cpuids)` and `module_init()/module_exit()`.
- Runtime success signals include successful `edac_mc_add_mc()` per IMC, `mce_register_decode_chain()` registration, and optional debugfs creation under `skx_test`.
- `CONFIG_EDAC_DEBUG` enables synthetic-address injection through the debugfs `addr` file.
- Failure paths are explicit and should surface as `-ENODEV`, `-EBUSY`, or PCI/config-read errors during probe.

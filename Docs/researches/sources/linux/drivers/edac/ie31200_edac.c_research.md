# Research: sources/linux/drivers/edac/ie31200_edac.c

## Purpose
`ie31200_edac.c` supports Intel Xeon E3/Core-derived host bridge DRAM controllers across several generations, from Sandy Bridge through recent Raptor/Bartlett Lake variants. It discovers one or more integrated memory controllers via MCHBAR windows, decodes DIMM population from generation-specific address-decode registers, and reports ECC events either by polling or by coupling MCE notifications with MMIO ECC error logs.

## Important APIs/data structures
- `struct res_config`: the core abstraction for per-generation register layouts, MCHBAR masks, error-log offsets, DIMM decode masks, and CMCI/MSR behavior.
- `struct ie31200_priv`: per-memory-controller private state containing the mapped window, ECC log pointers, controller config, and a synthetic `struct device` when multiple MCs share one PCI function.
- `struct ie31200_error_info`: captured status and per-channel ECC logs.
- `populate_dimm_info()` / `ie31200_get_dimm_config()`: decode DIMM size, ranks, and width from generation-specific MAD registers.
- `ie31200_get_and_clear_error_info()` / `ie31200_process_error_info()`: read ECC logs and convert them into EDAC events.
- `mce_handler()`: MCE notifier that triggers MMIO ECC-log processing on CMCI-capable generations.

## Control flow
Probe starts when the PCI host bridge matches one of many device IDs in `ie31200_pci_tbl`, each of which points at a `res_config`. `ie31200_init_one()` enables the PCI device and calls `ie31200_probe1()`. That routine first checks `ecc_capable()`, then registers each present memory controller instance by calling `ie31200_register_mci()` once per `cfg->imc_num`.

`ie31200_register_mci()` determines channel count from `CAPID0`, allocates an EDAC controller with chip-select and channel layers, maps the controller's slice of MCHBAR, and points `c0errlog`/`c1errlog` at the generation-specific ECC log registers. Because newer SoCs can expose multiple memory controllers behind a single PCI device, the first controller uses `pdev->dev` as the EDAC identity and later controllers use an embedded synthetic `device`.

DIMM discovery reads per-channel MAD DIMM registers, extracts size/rank/width fields through the masks in `res_config`, and creates one EDAC DIMM entry per rank. Error handling then depends on generation. Older controllers rely on PCI `ERRSTS` bits plus MMIO error logs, while newer CMCI/DDR5-style parts use MMIO error logs and an MSR write to clear CE/UE bits. In CMCI mode the controller does not install a poll callback; instead the MCE notifier filters memory-related events and calls `mce_check()` to read and clear logs from all registered MCs.

Removal unregisters the MCE notifier if used, unregisters each EDAC controller, unmaps windows, and drops any synthetic devices.

## Dependencies
- Linux PCI and MCHBAR MMIO access.
- EDAC core APIs for multi-layer controller registration and error reporting.
- x86 MCE notifier chain for CMCI-style generations.
- MSR writes for clearing ECC log state on recent parts.
- `linux/io-64-nonatomic-lo-hi.h` because the hardware documentation forbids certain 64-bit access patterns.

## Integration points
- Large PCI ID table allows one driver to cover multiple Intel client/server host bridge generations.
- Uses EDAC synthetic device IDs for additional memory controllers attached to a single PCI function.
- Couples x86 machine-check notification with controller-local error logs rather than relying solely on MCE payloads.
- Exposes one or two EDAC memory controllers depending on the platform's `res_config`.

## Risks
- `nr_channels` is a global rather than per-controller field, which is acceptable for homogeneous systems but awkward if future parts vary.
- Newer generations clear error state via MSR, older ones via PCI `ERRSTS`; mistakes in `res_config` can silently break reporting.
- DIMM decode relies entirely on bit masks in `res_config`, so adding a new device ID with wrong masks would produce incorrect topology or rank numbering.
- The multi-controller synthetic-device logic is necessary for EDAC uniqueness and is easy to regress during cleanup paths.

## Test/build signals
- Build signals: requires PCI, EDAC, x86 MCE, MSR helpers, and split 64-bit MMIO reads.
- Probe-time signals: logs channel mode and DIMM geometry under EDAC debug; rejects non-ECC-capable parts early.
- Runtime signals: CE/UE events come either from polling or MCE-triggered MMIO log collection, with syndrome and rank/channel data extracted from `res_config`.
- Good regressions include one- versus two-IMC platforms, CMCI versus polling mode, and MSR-based clearing on DDR5-era parts.

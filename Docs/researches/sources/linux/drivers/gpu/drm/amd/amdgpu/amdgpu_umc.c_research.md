# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.c

## Purpose

`amdgpu_umc.c` implements common Unified Memory Controller RAS support for AMDGPU. It converts UMC/MCA error addresses into retired-page records, queries and stores bad pages, handles poison interrupts and PASID-aware poison events, registers the UMC RAS block, iterates UMC channel topology, logs ECC records, and bridges physical-address and MCA-address translation through PSP/RAS callbacks.

## Important APIs/Data Structures

- `amdgpu_umc_page_retirement_mca()` handles MCA notifier page retirement for a single error address, channel, and UMC instance.
- `amdgpu_umc_handle_bad_pages()` queries error counts/addresses through SMU EEPROM, direct hardware callbacks, or firmware ECC info callbacks, then adds and saves bad pages.
- `amdgpu_umc_pasid_poison_handler()` and `amdgpu_umc_poison_handler()` dispatch poison-consumption events through reset, UniRAS, asynchronous retirement work, or SR-IOV virtualization hooks.
- `amdgpu_umc_ras_sw_init()` and `amdgpu_umc_ras_late_init()` register the UMC RAS block and request ECC IRQs.
- `amdgpu_umc_process_ecc_irq()` and `amdgpu_umc_uniras_process_ecc_irq()` dispatch interrupt records to classic RAS or UniRAS managers.
- `amdgpu_umc_fill_error_record()` writes `eeprom_table_record` entries from translated addresses.
- `amdgpu_umc_loop_channels()` abstracts topology traversal over nodes, UMC instances, and channels.
- `amdgpu_umc_mca_to_addr()` and `amdgpu_umc_pa2mca()` wrap RAS callback and PSP address translation paths.

## Control Flow

For classic page retirement, poison handling creates or receives a `ras_err_data`, calls `amdgpu_umc_handle_bad_pages()`, and resets the GPU when uncorrectable or deferred errors require it. `amdgpu_umc_handle_bad_pages()` chooses the query route. Without SMU EEPROM support, it first tries `amdgpu_dpm_get_ecc_info()` and then either direct RAS hardware operations or firmware ECC info callbacks. With SMU EEPROM support, it updates record counts and reads new EEPROM records. Bad pages are added, saved, and reported back to SMU as HBM bad-page counts and channel flags when configured.

MCA notifier retirement allocates a bounded record array, converts a UMC channel address through `amdgpu_umc_convert_error_address()` for supported IP versions, then records/saves the resulting bad pages if the global threshold allows it.

Topology helpers iterate all active UMC instances. If `adev->aid_mask` is set, traversal uses a flattened active mask across node and UMC instance counts. Otherwise it handles node-aware and legacy non-node topologies separately. Callback failures stop iteration and are logged with node/UMC/channel coordinates.

## Dependencies

- AMDGPU RAS manager, RAS EEPROM, SMU DPM ECC info, PSP RAS query address, MCA, KFD SRAM ECC flag, and reset infrastructure.
- Version-specific UMC helpers such as `umc_v6_7_convert_error_address()` for address conversion.
- Linux `sort.h` is included, and radix tree APIs are used for ECC error logging.
- `amdgpu_umc.h` provides topology macros, callback types, and `struct amdgpu_umc`/`struct amdgpu_umc_ras` definitions.

## Integration Points

- UMC IP-version files install `adev->umc.ras` callbacks for query, conversion, ECC-status update, retire flip bits, and MCA IPID parsing.
- RAS core calls the registered callbacks and interrupt dispatch paths during ECC events.
- KFD is notified of SRAM ECC conditions when poison/page retirement begins.
- SR-IOV VFs delegate poison handling to virtualization operations when available.
- PSP firmware is used for PA-to-MCA conversion and some address translation flows.
- SMU receives updated HBM bad-page and bad-channel counts after retirement.

## Risks

- Error-address translation is version-specific. Unsupported UMC IPs currently warn and return failure for some retirement paths.
- `amdgpu_umc_handle_bad_pages()` allocates `err_addr` before some query branches and can allocate again inside branches; changes must avoid leaks and double-free while preserving the requirement to clear hardware status even on allocation failure.
- Reset policy depends on `reset`, RMA state, deferred-error counts, and platform type. A wrong decision can either miss required recovery or reset unnecessarily.
- Topology iteration depends on active masks, node counts, and UMC instance counts. Misconfigured masks can skip channels or call hardware callbacks for harvested instances.
- EEPROM record interpretation has legacy and newer channel-index/NPS encodings that must remain compatible with saved records.

## Test/Build Signals

- Build signal: RAS, MCA, PSP, and UMC callback types must compile together across supported ASIC configurations.
- Initialization signal: `amdgpu_umc_ras_sw_init()` registers a RAS block named `umc`, and late init obtains `gmc.ecc_irq` when supported.
- Runtime signal: injected ECC events should increment CE/UE/DE counters, create bad-page records, and dispatch through classic RAS or UniRAS depending on platform configuration.
- Reset signal: poison events that require reset schedule GPU recovery while CPU-connected/APU paths avoid duplicate page retirement.
- Address-translation signal: `amdgpu_umc_mca_to_addr()` and `amdgpu_umc_pa2mca()` return expected MCA/PA values for supported memory partitions.

# Research: sources/linux/drivers/accel/amdxdna/aie2_pci.c

## Purpose
- Implements the AIE2-family AMD XDNA device backend: firmware bring-up, mailbox and security-processor startup, runtime suspend/resume hooks, solver callbacks, and the device-specific `GET_INFO`/`GET_ARRAY` query paths.

## Important APIs/Data Structures
- Core lifecycle helpers: `aie2_init()`, `aie2_hw_start()`, `aie2_hw_stop()`, `aie2_hw_suspend()`, `aie2_hw_resume()`, `aie2_fini()`.
- Firmware helpers: `aie2_mgmt_fw_init()`, `aie2_mgmt_fw_query()`, `aie2_xdna_reset()`, `aie2_get_mgmt_chann_info()`.
- Solver integration: `aie2_xrs_load()`, `aie2_xrs_unload()`, `aie2_xrs_set_dft_dpm_level()` via `aie2_xrs_actions`.
- Query plumbing: `aie2_get_info()` plus handlers for AIE status, metadata, firmware version, sensors, telemetry, resource info, and hardware-context summaries.
- Device state centers on `struct amdxdna_dev_hdl`, its mailbox channel resources, firmware metadata, DPM state, and `xdna->client_list`.

## Control Flow
- `aie2_init()` rejects hypervisors, allocates the device handle, loads firmware from the per-device path, maps required BARs, allocates MSI-X vectors, creates the PSP handle, starts hardware, initializes the column solver, then enables mailbox messaging and runtime PM.
- `aie2_hw_start()` enables PCI, builds the management mailbox, initializes SMU and PSP, reads firmware-owned mailbox layout from SRAM, starts the mailbox IRQ channel, runs firmware runtime configuration, initializes power state, queries firmware metadata, and allocates async error handling.
- `aie2_hw_stop()` unwinds the same stack in reverse order: runtime config, firmware suspend, mailbox teardown, PSP stop, SMU shutdown, async error free, then `pci_disable_device()`.
- Suspend and resume walk every client hardware context before or after the low-level stop/start sequence so context state tracks runtime PM.
- User queries funnel through `aie2_get_info()`, which runtime-resumes the device, dispatches by `args->param`, then drops the PM reference.

## Dependencies
- Depends on AIE2-specific helpers declared in [aie2_pci.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/accel/amdxdna/aie2_pci.h), mailbox transport from `amdxdna_mailbox*`, context tracking from `amdxdna_ctx*`, PM glue from `amdxdna_pm*`, and per-device register tables from the `npu*_regs.c` files.
- Uses DRM core, PCI, firmware loading, MSI-X, PMF telemetry hooks, and Linux workqueue or copy_to_user infrastructure.

## Integration Points
- Supplies the `aie2_ops` backend referenced by the per-device descriptors in the NPU register-table files.
- Couples the generic PCI driver in `amdxdna_pci_drv.c` to firmware-specific transport, solver allocation, and user-visible info queries.
- Bridges hardware-context accounting to firmware health and telemetry by iterating `xdna->client_list` and `amdxdna_hwctx_walk()`.

## Risks
- Startup is long and stateful; missing one unwind step can leak IRQs, mailbox resources, or leave firmware half-started.
- Query handlers mix user-copy validation with live firmware calls, so buffer-size mistakes or PM sequencing bugs can become user-visible failures.
- Runtime resume assumes solver, firmware, and hardware-context reconstruction stay consistent across suspend cycles.

## Test/Build Signals
- Build signals: successful linkage against `aie2_ops`, mailbox helpers, PSP/SMU helpers, telemetry helpers, and PM runtime wrappers.
- Runtime signals: firmware load logs, successful mailbox-channel discovery, working `GET_INFO` telemetry and sensor queries, and clean suspend/resume without losing hardware contexts.

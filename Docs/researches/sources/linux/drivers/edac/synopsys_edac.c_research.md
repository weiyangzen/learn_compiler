# Research: sources/linux/drivers/edac/synopsys_edac.c

## Purpose
`synopsys_edac.c` is a platform-driver EDAC implementation for Synopsys DDR ECC controllers as integrated in Xilinx Zynq, ZynqMP, and related SoCs. It abstracts platform-specific register layouts through `synps_platform_data`, detects whether ECC is enabled, polls or services interrupts for CE/UE events, reports them through the EDAC core, and optionally exposes debug interfaces for data poisoning and error injection.

## Important APIs/Data Structures
- `struct synps_edac_priv` stores the mapped register base, lock, per-controller counters, decoded error state, platform behavior table, and optional address-map state for debug injections.
- `struct synps_platform_data` is the key dispatch table: it selects the platform type, error-log reader, memory-type decoder, device-width decoder, optional memory-info callback, and quirk flags.
- Error snapshots are held in `struct synps_ecc_status` with nested `struct ecc_error_info` records for CE and UE.
- `zynq_get_error_info()` and `zynqmp_get_error_info()` implement the two main ECC status extraction paths.
- `handle_error()` translates controller-local status into EDAC events via `edac_mc_handle_error()`.
- `setup_irq()`, `enable_intr()`, `disable_intr()`, and `intr_handler()` implement the interrupt-driven path for platforms that advertise `DDR_ECC_INTR_SUPPORT`.
- Debug facilities include sysfs attributes `inject_data_error` and `inject_data_poison` plus address-map builders such as `setup_row_address_map()` and `setup_address_map()`.

## Control Flow
- `mc_probe()` maps the controller registers, retrieves the matching `synps_platform_data` from device tree, allocates a one-csrow/one-channel EDAC instance, and rejects the device if `get_ecc_state()` says ECC is disabled.
- It initializes driver state with `mc_init()`. For interrupt-capable platforms, it installs IRQ handling through `setup_irq()`. It then registers with the EDAC core via `edac_mc_add_mc()`.
- In interrupt mode, `intr_handler()` validates that the IRQ corresponds to ECC status, calls the platform’s `get_error_info()` method, accumulates totals, reports via `handle_error()`, and clears controller interrupt state.
- In polling mode, `check_errors()` performs the same read/accumulate/report sequence without the IRQ wrapper.
- `handle_error()` formats different messages for newer interrupt-capable DDRC variants versus older Zynq layouts, then emits corrected or uncorrected EDAC events and clears the cached status structure.
- Under `CONFIG_EDAC_DEBUG`, the driver can create sysfs control files, derive row/column/bank/rank mapping from the controller’s address-map registers, and program poison / flip registers to inject test faults.
- `mc_remove()` disables interrupts when needed, removes debug attributes, unregisters the controller from EDAC, and frees the MC object.

## Dependencies
- Uses platform-device and device-tree APIs: `of_device_get_match_data()`, `devm_platform_ioremap_resource()`, and OF match tables.
- Depends on the EDAC core for controller allocation, row/channel description, and event reporting.
- Uses locking and raw MMIO register access for controller CSR sequencing.
- Optional test/injection features rely on `CONFIG_EDAC_DEBUG`.

## Integration Points
- Registers as `synopsys-edac` through `module_platform_driver()`, with compatibility determined by `synps_edac_match`.
- Connects controller-generated ECC notifications to EDAC through either IRQ delivery or periodic EDAC polling via `mci->edac_check`.
- Exposes debug/test controls through sysfs and internal EDAC debug infrastructure on platforms that support poisoning.
- The `quirks` flags allow one driver body to support older Zynq controllers and newer ZynqMP/Synopsys variants without duplicating probe or report logic.

## Risks
- The controller has multiple incompatible register layouts; the correctness of reporting depends on the selected `synps_platform_data` being accurate.
- Some interrupt-capable revisions self-clear CE/UE bits while others require explicit acknowledge writes; using the wrong quirk would lose or duplicate events.
- Address-map reconstruction for poison injection is complex and gated behind debug builds; stale assumptions there would mainly affect validation rather than production reporting.
- `get_ecc_state()` can reject partially supported width/ECC combinations, so platform bring-up depends on the controller being configured exactly as expected.

## Test/Build Signals
- Build-time signals include `module_platform_driver(synps_edac_mc_driver)`, the OF match table, and optional `CONFIG_EDAC_DEBUG` sysfs/debug paths.
- Runtime probe success requires ECC-enabled hardware, successful `edac_mc_alloc()` / `edac_mc_add_mc()`, and, on IRQ-capable platforms, successful `setup_irq()`.
- Debug/test hooks exist for both poison-address programming and direct error injection, giving this driver stronger in-tree validation affordances than many EDAC drivers.
- Polling support is implicit through `check_errors()` for platforms without interrupt support.

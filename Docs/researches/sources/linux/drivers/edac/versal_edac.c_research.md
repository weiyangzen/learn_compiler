# Research: sources/linux/drivers/edac/versal_edac.c

## Purpose
`versal_edac.c` is the EDAC driver for AMD/Xilinx Versal DDRMC hardware. It combines local DDRMC/NOC register access with platform firmware event delivery: firmware signals correctable or non-correctable DDRMC errors, the driver reads controller-local ECC logs, reconstructs a physical address from address-decoder registers, reports the event to EDAC, and optionally exposes debugfs-based error injection.

## Important APIs/Data Structures
- `struct edac_priv` holds the DDRMC and NOC MMIO bases, per-controller counters, decoded ECC status, controller ID, address-map arrays, and optional debugfs state.
- `union ecc_error_info` models the encoded ECC location vector (burst position, rank, bank, group, column, row, and high row bits).
- `struct ecc_status` stores CE/UE records for up to two channels and identifies the active error type.
- `get_ce_error_info()`, `get_ue_error_info()`, and `get_error_info()` read and clear the hardware error logs.
- `convert_to_physical()` maps controller-local row/column/bank/group/rank/channel information back to a physical address using address-decoder tables captured from the NOC block.
- `handle_error()` formats the final message and calls `edac_mc_handle_error()`.
- `err_callback()` is the firmware event callback registered with the Xilinx event manager.
- Under `CONFIG_EDAC_DEBUG`, poison and flip-register helpers plus `create_debugfs_attributes()` enable CE/UE injection at a chosen address.

## Control Flow
- `mc_probe()` maps the `"base"` DDRMC resource and `"noc"` companion resource, rejects the device if `get_ecc_state()` says ECC is disabled, derives the controller index with `emif_get_id()`, and computes csrow/channel counts from `XDDR_REG_CONFIG0`.
- It allocates a variable-sized EDAC MC, initializes private state, and calls `mc_init()` to set caps and DIMM defaults before registering with EDAC via `edac_mc_add_mc()`.
- The driver then registers `err_callback()` with platform firmware using `xlnx_register_event()` for both correctable and non-correctable DDRMC event masks.
- On a firmware event, `err_callback()` determines whether the event is CE or UE, calls `get_error_info()` to read ECCR status/address registers, then delegates reporting to `handle_error()`.
- `get_error_info()` also unlocks PCSR registers, clears the hardware error status registers, and relocks them, so the callback both consumes and acknowledges the event.
- `handle_error()` increments totals, reconstructs the physical location using `convert_to_physical()`, and emits either corrected or uncorrected EDAC events.
- With debug enabled, `setup_address_map()` snapshots the decoder bit layout and debugfs files let a tester select an address and inject CE or UE faults by programming the NOC match registers and ECC flip registers.
- `mc_remove()` disables interrupts, removes debugfs, unregisters the event callback, and removes the MC from EDAC.

## Dependencies
- Uses platform resources and OF matching for probe.
- Depends on Xilinx firmware services: `xlnx_register_event()`, `xlnx_unregister_event()`, and event-mask definitions from the event manager header.
- Relies on EDAC core APIs for allocation and event reporting.
- Optional debug flows depend on `CONFIG_EDAC_DEBUG` and EDAC debugfs helpers.

## Integration Points
- Registered as `xilinx-ddrmc-edac` via `module_platform_driver()`.
- Bridges firmware-reported PMC error events into direct DDRMC register reads and EDAC event reports.
- The NOC address-decoder registers are a critical integration surface: they supply the bit-placement tables needed for physical-address reconstruction and injection setup.

## Risks
- Reporting accuracy depends on the address-map extraction logic staying aligned with the Versal NOC register format.
- The driver clears DDRMC error status inside `get_error_info()` and the ISR status in `err_callback()`, so callback sequencing must stay correct or events could be dropped.
- Probe defers when firmware access is denied (`-EACCES` translated to `-EPROBE_DEFER`), making driver availability contingent on system firmware state.
- The debug UE injection helper writes flip registers asymmetrically; production reporting is unaffected, but debug workflows are sensitive to exact register programming.

## Test/Build Signals
- Build-time signals include the OF match table, firmware-header dependencies, and `module_platform_driver(xilinx_ddr_edac_mc_driver)`.
- Runtime success requires ECC enabled in hardware, successful EDAC registration, and successful firmware event subscription.
- `CONFIG_EDAC_DEBUG` adds substantial validation surface through debugfs `inject_ce`, `inject_ue`, and `address`.
- Event-driven operation is a key signal: unlike pure polling drivers, useful runtime coverage depends on firmware raising the DDRMC event masks this file registers for.

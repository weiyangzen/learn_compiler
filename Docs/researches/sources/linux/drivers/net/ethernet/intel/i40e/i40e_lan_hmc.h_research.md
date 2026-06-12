# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_lan_hmc.h

## Purpose

`i40e_lan_hmc.h` defines the LAN-specific HMC interface for i40e. It describes Tx/Rx queue context structures in software form, LAN HMC object resource types, HMC layout models, object create/delete request structures, and public entry points for LAN HMC initialization, configuration, shutdown, and queue context programming.

## Important APIs/Data Structures

- `struct i40e_hmc_obj_rxq` is the software representation of an Rx queue context, including ring base, length, buffer sizes, descriptor type/size, CRC stripping, flow control, header split, Rx max size, TPH controls, threshold, and prefetch enable.
- `struct i40e_hmc_obj_txq` is the software Tx queue context, including ring base, length, new-context bit, flow control/timestamp/FD controls, head writeback fields, TPH controls, CRC, ready list, and ready-list action.
- `enum i40e_hmc_obj_rx_hsplit_0` defines Rx header-split mode bits.
- `struct i40e_hmc_obj_fcoe_cntx` and `struct i40e_hmc_obj_fcoe_filt` reserve FCoE context/filter shapes.
- `enum i40e_hmc_lan_object_size` encodes context size exponents used by hardware.
- Size constants define expected Tx/Rx/FCoE object sizes and 512-byte base alignment.
- `enum i40e_hmc_lan_rsrc_type` names full LAN, Tx, Rx, FCoE context, and FCoE filter object classes.
- `enum i40e_hmc_model` selects direct-preferred, direct-only, paged-only, or unknown HMC backing model.
- `struct i40e_hmc_lan_create_obj_info` and `struct i40e_hmc_lan_delete_obj_info` package object lifecycle requests.
- Public functions include `i40e_init_lan_hmc`, `i40e_configure_lan_hmc`, `i40e_shutdown_lan_hmc`, and Tx/Rx queue context set/clear functions.

## Control Flow

The declared lifecycle is:

1. `i40e_init_lan_hmc()` sizes and records the LAN HMC object layout.
2. `i40e_configure_lan_hmc()` allocates backing memory and programs hardware FPM base/count registers using a chosen HMC model.
3. Queue setup calls `i40e_set_lan_tx_queue_context()` or `i40e_set_lan_rx_queue_context()` with populated software context structures.
4. Queue teardown calls the clear-context helpers.
5. Driver shutdown calls `i40e_shutdown_lan_hmc()`.

## Dependencies

- Includes `i40e_hmc.h` for generic HMC metadata and object-management functions.
- Forward-declares `struct i40e_hw`.
- Depends on Linux integer types and bitfield-compatible sizes through the wider kernel include context.
- The implementation depends on hardware register definitions and allocation/debug helpers.

## Integration Points

- Implemented by `i40e_lan_hmc.c`.
- Used by queue setup/teardown code elsewhere in the i40e driver to program hardware queue contexts.
- Builds on generic HMC memory management from `i40e_hmc.c`.
- Tx/Rx context layouts must match hardware context bit definitions used in `i40e_lan_hmc.c`'s `i40e_context_ele` tables.

## Risks

- Software structure field sizes are intentionally larger than the exact hardware bit widths for fields crossing byte boundaries; changing them can break context packing.
- Object size constants and context mapping tables must stay synchronized with hardware and firmware expectations.
- `I40E_HMC_MODEL_DIRECT_PREFERRED` may fall back to paged mode in implementation, so callers should not assume direct backing unless they request direct-only and check return values.
- FCoE structures are placeholders for debugging-oriented contexts; code using them should not infer rich semantic fields from these reserved arrays.

## Test/Build Signals

- Compile coverage validates prototypes and structure use across the driver.
- Runtime signals include successful LAN HMC initialization/configuration and queue enablement.
- Queue context tests should verify that Tx/Rx rings can be started, stopped, and reconfigured without hardware context errors.
- Cross-endian build or sparse testing is useful because context packing depends on field sizes and byte order in the implementation.

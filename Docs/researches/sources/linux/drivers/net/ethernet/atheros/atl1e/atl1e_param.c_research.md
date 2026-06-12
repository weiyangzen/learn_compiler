# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/atl1e_param.c

## Purpose

`atl1e_param.c` handles module parameter definition and validation for the atl1e driver. It translates per-board user-supplied integer arrays into adapter settings for TX descriptor count, RX memory size, interrupt moderation, and media type, applying defaults when parameters are omitted or invalid.

## Important APIs and Data Structures

The file defines `ATL1E_PARAM`, a macro that creates an integer array, count variable, `module_param_array_named`, and `MODULE_PARM_DESC` entry for each option. Supported options are `tx_desc_cnt`, `rx_mem_size`, `media_type`, and `int_mod_timer`.

`struct atl1e_option` describes validation rules using `enable_option`, `range_option`, or `list_option`, with default value and range/list metadata. `atl1e_validate_option` validates one integer against an `atl1e_option`, logs accepted or rejected values through `netdev_info`, and replaces invalid values with defaults.

The public function in this file is `atl1e_check_options(struct atl1e_adapter *adapter)`, which writes validated settings into `adapter->tx_ring.count`, `adapter->rx_ring.page_size`, `adapter->hw.imt`, and `adapter->hw.media_type`.

## Control Flow

At module load, the kernel module-parameter framework fills option arrays and `num_*` counts. During adapter initialization, `atl1e_check_options` uses `adapter->bd_number` to select the per-board value from each array. If the board number exceeds the configured maximum, it logs that defaults will be used.

For each option, the function constructs a local `atl1e_option`, checks whether a user value exists for the current board, validates it if present, and otherwise applies the default. TX descriptor count is rounded down to a multiple of four with `& 0xFFFC`; RX memory size is converted from KiB to bytes; interrupt moderation is stored as a 2-us-resolution count; media type is bounded from auto-sensor through 10M half-duplex.

## Dependencies

The file includes `<linux/netdevice.h>` and `atl1e.h`. It depends on kernel module parameter macros, netdev logging, `struct atl1e_adapter`, ring structures, hardware configuration fields, and media constants such as `MEDIA_TYPE_AUTO_SENSOR` and `MEDIA_TYPE_10M_HALF`.

## Integration Points

`atl1e_main.c` calls `atl1e_check_options` during probe before software and hardware initialization. The values set here directly affect later ring allocation (`tx_ring.count`, `rx_ring.page_size`), interrupt timer programming (`hw.imt`), and PHY/autonegotiation behavior (`hw.media_type`).

The module-parameter interface is user-facing through driver load options. Per-board arrays allow separate configuration for multiple adapters up to `ATL1E_MAX_NIC`.

## Risks

The comments for valid ranges do not exactly match some constants, so maintainers should trust the actual min/max macros over prose. Invalid options silently fall back after logging, which can surprise users expecting hard failure. `ATL1E_MAX_NIC` arrays are indexed by board number; the code warns on out-of-range boards but still uses defaults, so large multi-adapter systems get no per-board customization past the limit.

TX descriptor count masking can turn a valid user value into a lower multiple of four; callers must be prepared for the adjusted value. RX memory size directly affects coherent DMA ring sizing in the main driver, so excessive values increase allocation pressure even when accepted by the range check.

## Test and Build Signals

Build signals include successful generation of module parameters and access to adapter fields from `atl1e.h`. Runtime test signals include loading the module with omitted, valid, invalid, minimum, maximum, and per-board parameter arrays; verifying log messages; checking final ring sizes and interrupt moderation values; and confirming media-type settings produce expected autonegotiation or forced speed behavior during probe/open.

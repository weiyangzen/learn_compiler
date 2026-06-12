# Research: sources/linux/drivers/net/wireless/ti/wl1251/init.c

## Purpose
`init.c` performs the post-boot firmware initialization sequence for the wl1251 legacy mac80211 driver. It programs encryption defaults, firmware templates, memory/data-path layout, RX/TX queues, PHY behavior, coexistence, beacon handling, data-path enablement, and default power authorization.

## Important APIs/Data Structures
Key exported routines are `wl1251_hw_init()` and helper stages such as `wl1251_hw_init_templates_config()`, `wl1251_hw_init_mem_config()`, `wl1251_hw_init_rx_config()`, and `wl1251_hw_init_power_auth()`. The file allocates and fills `wl->target_mem_map` (`struct wl1251_acx_mem_map`) and `wl->data_path` (`struct acx_data_path_params_resp`). TX queue setup uses `struct acx_tx_queue_qos_config` and AC queue constants from `init.h`.

## Control Flow
`wl1251_hw_init()` is linear and fail-fast: hardware encryption, templates, memory map, data path parameters, RX filters, TX queues, PHY, connection monitoring, beacon filter, PTA, energy detection, beacon/broadcast settings, RX path enable, TX path enable, then CAM power authorization. Error exits free `wl->data_path` and/or `wl->target_mem_map` depending on how far initialization progressed.

## Dependencies
This file depends heavily on `acx.h` and `cmd.h` helper commands for firmware configuration. It also uses `reg.h` RX filter constants and `wl12xx_80211.h` template structure sizes.

## Integration Points
`wl1251_op_start()` in `main.c` calls `wl1251_hw_init()` after firmware boot and before station ID setup. TX/RX code later relies on `wl->data_path` addresses and target memory map data populated here.

## Risks
Partial initialization can leave allocated fields unless all callers follow the error path. Queue thresholds derive from firmware-reported memory blocks, so corrupt or incompatible firmware data can affect flow control. Template sizes must match firmware expectations.

## Test/Build Signals
Build coverage should compile this file with the rest of `wl1251`. Runtime signals are firmware boot success, the info log showing TX/RX block counts, and absence of ACX command failures during interface start.

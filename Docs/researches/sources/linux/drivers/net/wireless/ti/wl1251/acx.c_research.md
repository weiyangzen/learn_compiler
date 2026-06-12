# Research: sources/linux/drivers/net/wireless/ti/wl1251/acx.c

## Purpose
This file implements WL1251 ACX information-element helpers. Each helper allocates a packed ACX command structure, fills firmware configuration or query fields, sends it with `wl1251_cmd_configure()` or `wl1251_cmd_interrogate()`, updates selected driver state, and frees the temporary buffer.

## Important APIs/Data Structures
- Configuration helpers cover frame rates, station id, default key, wake conditions, sleep authorization, TX power, feature flags, data path params, RX lifetime/config, slot time, multicast table, RTS threshold, beacon filter, connection monitor, softgemini coexistence, CCA, DTIM/broadcast PS behavior, AID, RSSI threshold, preamble, CTS protection, memory config, TBTT/DTIM, BET, ARP filter, AC config, and TID config.
- Query helpers include firmware version, memory map, TSF info, and firmware statistics.
- Most payload types come from `acx.h`, including `struct acx_header`-prefixed packed ABI structures.

## Control Flow
The common pattern is: log with `wl1251_debug()`, allocate with `kzalloc_obj()`, populate fields, call `wl1251_cmd_configure()` or `wl1251_cmd_interrogate()`, warn on negative return or firmware status, free, and return the result. `wl1251_acx_data_path_params()` is two-phase: configure path parameters, then interrogate returned ring/control addresses and validate `CMD_STATUS_SUCCESS`. `wl1251_acx_mem_cfg()` fills nested memory and queue config blocks before sending `ACX_MEM_CFG`.

## Dependencies
This file includes `acx.h`, Linux allocation/string helpers, `wl1251.h`, `reg.h`, `cmd.h`, and `ps.h`. It depends on the command-mailbox implementation in `cmd.c` and packed ACX layouts/constants from `acx.h`.

## Integration Points
- Called from boot/init/main/power-save paths to program firmware after boot and during association/runtime configuration.
- `debugfs.c` uses `wl1251_acx_statistics()` to refresh firmware counters.
- `event.c` uses `wl1251_acx_event_mbox_mask()` through `wl1251_event_unmask()`.
- Boot uses `wl1251_acx_fw_version()` after firmware start.

## Risks
- Many helpers allocate small temporary buffers and rely on all command buffers being DMA-compatible; allocation failures propagate but can leave partial initialization.
- Several firmware fields have hard-coded defaults or FIXME comments, such as packet-detection threshold and data-path response id ambiguity.
- `wl1251_acx_group_address_tbl()` copies `mc_list_len * ETH_ALEN` into a fixed table but does not locally clamp to `ACX_MC_ADDRESS_GROUP_MAX`.
- Endianness is inconsistent by field because the firmware ABI structures mix raw integers and explicit little-endian types; changes must follow existing ABI expectations.
- `wl1251_acx_statistics()` returns `-ENOMEM` on interrogate failure regardless of the real command error.

## Test/Build Signals
- Build verifies that ACX ids and struct layouts are visible.
- Runtime signals include firmware configuration warnings, successful boot/init, association behavior, power-save transitions, multicast filtering, debugfs statistics reads, and scan/event operation.
- Hardware or firmware-emulation tests should exercise each helper during normal init and association because most errors appear only as firmware command failures.

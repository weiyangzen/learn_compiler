# Research: sources/linux/drivers/hsi/hsi_boardinfo.c

## Purpose
This file provides the static board-info registration path for HSI clients. Board files can register arrays of `struct hsi_board_info`, which the HSI core later scans when controllers are registered.

## Important APIs/Data Structures
- `LIST_HEAD(hsi_board_list)` is the global list of registered board client descriptors.
- `struct hsi_cl_info` is the internal list wrapper declared in `hsi_core.h`.
- `hsi_register_board_info()` allocates wrappers, copies board info entries, and appends them to `hsi_board_list`.

## Control Flow
- Early board code calls `hsi_register_board_info(info, len)`.
- The function allocates `len` contiguous `struct hsi_cl_info` entries.
- It copies each board-info record and adds the wrapper to the global list.
- Later, `hsi_scan_board_info()` in `hsi_core.c` matches entries by controller ID and port and creates HSI clients.

## Dependencies
- Includes public HSI definitions from `linux/hsi/hsi.h`.
- Uses Linux list and slab allocation helpers.
- Shares the internal `hsi_board_list` and `struct hsi_cl_info` contract with `hsi_core.h` and `hsi_core.c`.

## Integration Points
- Exporting `hsi_board_list` lets the HSI core scan the registered descriptors.
- Complements the device-tree client creation path in `hsi_core.c`; both result in registered `struct hsi_client` devices on the HSI bus.

## Risks
- The function copies `struct hsi_board_info` shallowly; pointed-to configuration arrays and platform data must remain valid until the core duplicates or consumes them.
- The list has no removal path in this file, which matches early board registration assumptions.
- Allocation is all-or-nothing for the array; failure returns `-ENOMEM` and registers no entries.

## Test/Build Signals
- Built as part of the HSI framework.
- Successful static registration is observed indirectly when a later controller registration creates clients matching `hsi_id` and `port`.

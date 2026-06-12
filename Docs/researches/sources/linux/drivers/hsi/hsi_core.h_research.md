# Research: sources/linux/drivers/hsi/hsi_core.h

## Purpose
This private HSI framework header declares internal board-registration state shared between `hsi_boardinfo.c` and `hsi_core.c`.

## Important APIs/Data Structures
- `struct hsi_cl_info` wraps a `struct hsi_board_info` with a `list_head`.
- `extern struct list_head hsi_board_list` declares the global board-info list.

## Control Flow
- `hsi_register_board_info()` creates `hsi_cl_info` entries and appends them to `hsi_board_list`.
- `hsi_scan_board_info()` iterates `hsi_board_list` when an HSI controller is registered and instantiates clients on matching ports.

## Dependencies
- Includes `linux/hsi/hsi.h` for `struct hsi_board_info`.
- Assumes Linux list primitives are available through included headers in the C files using this header.

## Integration Points
- This header is intentionally internal to the HSI framework and not a public client/controller API.
- It bridges static board-file registration with dynamic HSI bus device creation.

## Risks
- Exposing the list symbol outside the two core files would make ordering and lifetime harder to reason about; the boardinfo file explicitly documents that external users should not manipulate it.
- Any change to `struct hsi_cl_info` must preserve the scan/register assumptions in both users.

## Test/Build Signals
- Compile coverage validates that boardinfo and core agree on the wrapper structure.
- Runtime signal is successful client creation from board-info entries during `hsi_register_controller()`.

# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/port.h

## Purpose
Declares mlx5e Ethernet port register helper APIs and FEC policy constants.

## Important APIs/Data Structures
The header exposes PTYS autoneg/proto helpers, link speed query, PBMC/SBPR/SBCM shared-buffer accessors, priority-to-buffer mapping helpers, and FEC get/set/capability functions. It defines FEC policy enum values used by ethtool-facing code.

## Control Flow
Callers use query helpers to inspect firmware register state, then set helpers to update selected fields. FEC callers typically check support, get active/configured mode, and apply requested policy through `mlx5e_set_fec_mode()`.

## Dependencies
Includes `linux/mlx5/driver.h` and `en.h`, making firmware register/capability types and `mlx5_core_dev` available.

## Integration Points
Used by `port.c`, `port_buffer.c`, and external mlx5e link/ethtool/DCB code. It is a low-level boundary between feature policy and firmware register access.

## Risks
The FEC enum values must match firmware/ethtool mapping expectations. Port buffer callers depend on PBMC/SBPR/SBCM helpers preserving unrelated register fields.

## Test/Build Signals
Compile errors usually reflect firmware register or FEC enum changes. Runtime tests should use ethtool and DCB/PFC workflows that call these helpers.

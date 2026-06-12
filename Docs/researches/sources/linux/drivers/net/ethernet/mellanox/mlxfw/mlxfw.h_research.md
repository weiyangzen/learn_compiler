# Research: sources/linux/drivers/net/ethernet/mellanox/mlxfw/mlxfw.h

## Purpose
`mlxfw.h` defines the public interface between Mellanox device drivers and the shared firmware flashing helper. It describes the device wrapper, firmware FSM states and errors, operation callbacks implemented by hardware-specific drivers, logging helpers, and the public flash entry point.

## Important APIs And Data Structures
- `struct mlxfw_dev` carries device ops, PSID, PSID size, and devlink pointer.
- `struct mlxfw_dev_ops` provides callbacks for component query, FSM lock/update/download/verify/activate/reactivate/query/cancel/release.
- `enum mlxfw_fsm_state`, `enum mlxfw_fsm_state_err`, and `enum mlxfw_fsm_reactivate_status` define the shared FSM protocol.
- `mlxfw_firmware_flash()` is either declared as the real API when `CONFIG_MLXFW` is reachable or provided as an `-EOPNOTSUPP` stub.

## Control Flow
Consumer drivers populate `struct mlxfw_dev` and callbacks, then call `mlxfw_firmware_flash()` from their devlink flash handler. The implementation in `mlxfw_fsm.c` drives the callback sequence and reports progress through devlink. If the helper is not reachable, the inline stub returns immediately with unsupported status.

## Dependencies
- Linux firmware, netlink extended ACK, device, and devlink APIs.
- `CONFIG_MLXFW` reachability for real implementation selection.
- Device-specific Mellanox drivers must implement the callback contract.

## Integration Points
- `mlxfw_fsm.c` consumes every callback and enum defined here.
- MFA2 parser code supplies components to the FSM implementation, but consumers only include this public header.
- Devlink flash user requests enter device drivers and are delegated to this interface.

## Risks
- Callback semantics must be consistent across device drivers; a driver that reports states or sizes incorrectly can corrupt firmware update flow.
- The stub can hide missing Kconfig selections until runtime.
- FSM enum values map to user-visible errors and should remain stable with firmware expectations.
- `psid` and `psid_size` select applicable firmware components, so incorrect values can flash wrong or no components.

## Test/Build Signals
- Build tests should cover reachable and unreachable helper configurations.
- Runtime validation includes devlink flash progress notifications, error extack messages, and successful callback sequencing.
- Consumer-driver tests should verify all ops are implemented before exposing firmware flashing.

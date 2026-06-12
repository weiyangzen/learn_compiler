# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/fw_qos.h

## Purpose

`fw_qos.h` declares the public mlx4 firmware QoS helper interface. It defines fixed QoS dimensions, default VPP constants, the vport QoS parameter structure, and prototypes for port scheduler, VPP allocation, and vport QoS commands.

## Important APIs/Data Structures

- `MLX4_NUM_UP` and `MLX4_NUM_TC` define the firmware-facing array width of eight user priorities and eight traffic classes.
- `MLX4_DEFAULT_QOS_PRIO` and `MLX4_VPP_DEFAULT_VPORT` define default priority/vport constants used by QoS callers.
- `struct mlx4_vport_qos_param` contains `bw_share`, `max_avg_bw`, and `enable` per user priority.
- Declared APIs are `mlx4_SET_PORT_PRIO2TC()`, `mlx4_SET_PORT_SCHEDULER()`, `mlx4_ALLOCATE_VPP_get()`, `mlx4_ALLOCATE_VPP_set()`, `mlx4_SET_VPORT_QOS_get()`, and `mlx4_SET_VPORT_QOS_set()`.

## Control Flow

This header contains documentation comments and declarations only. The comments define expected sequencing constraints: VPP allocation is queried before distribution, VPP allocation is only valid after port type selection and while no QPs are open for the port, and vport QoS must be initialized before associating QPs with a vport although it can later be modified.

## Dependencies

The header includes `<linux/mlx4/cmd.h>` and `<linux/mlx4/device.h>`, so it depends on mlx4 command and device definitions. The implementation in `fw_qos.c` depends on these declarations and command constants.

## Integration Points

- QoS callers use this as the stable local interface for firmware QoS commands.
- `fw_qos.c` implements all declared functions.
- Capability parsing in `fw.c` determines whether higher layers should call these helpers.
- Per-VF or per-vport resource management can use the VPP and vport QoS APIs to map priorities to firmware scheduling resources.

## Risks

- The header documents constraints that are not enforced by the prototypes; callers must validate array sizes, sums, port state, and QP state.
- All array parameters are raw pointers, so misuse can lead to out-of-bounds reads in implementation.
- Unit semantics for `ratelimit`, `bw_share`, and `max_avg_bw` are firmware-defined and need matching admin/user documentation in callers.

## Test/Build Signals

Compile validation comes from users including this header and linking against `fw_qos.c`. Runtime signals are indirect: QoS commands should fail cleanly when unsupported and should round-trip expected values through query APIs after successful set operations.

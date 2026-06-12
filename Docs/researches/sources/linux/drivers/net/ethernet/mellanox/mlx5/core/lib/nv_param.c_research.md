# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/nv_param.c

## Purpose
This file registers and implements permanent devlink parameters backed by mlx5 nonvolatile MNVDA register configuration. It exposes SR-IOV enablement, total VF count, CQE compression type, and software parser L4 checksum mode.

## Important APIs/Data Structures
The public entry points are `mlx5_nv_param_register_dl_params` and `mlx5_nv_param_unregister_dl_params`. Local IFC structures model MNVDA headers and data payloads for global PCI config/capability, per-host-PF PCI config, software offload config/capability, and software acceleration config.

Helper macros `MLX5_SET_CFG_ITEM_TYPE`, `MLX5_SET_CFG_HDR_LEN`, and `MLX5_GET_CFG_HDR_LEN` prepare the register header. Core helpers `mlx5_nv_param_read` and `mlx5_nv_param_write` perform MNVDA access. Devlink callbacks implement get/set/validate flows for generic `ENABLE_SRIOV` and `TOTAL_VFS`, driver `cqe_compress_type`, and driver `swp_l4_csum_mode`.

## Control Flow
Each get callback initializes an MNVDA buffer, selects the desired type class and parameter index, reads the register, extracts fields, and populates the devlink context value. Set callbacks read the current object, update the field, and write the same register back. Validation callbacks check string choices, read capability registers when needed, and set extack messages on unsupported values.

SR-IOV settings first read global PCI capabilities, require per-PF support for per-PF devlink control, then update global mode bits before writing per-PF enable or total VF configuration. The software parser checksum mode supports a default getter/setter by reading the device default access mode and writing that value into the next access mode.

## Dependencies
The file depends on devlink parameter APIs, mlx5 register access (`mlx5_core_access_reg`), MNVDA register definitions, extack reporting helpers, mlx5 PF detection, and `devlink_priv` returning `struct mlx5_core_dev`.

## Integration Points
Core devlink setup calls the register/unregister functions for PF devices. Operators interact through devlink permanent parameters, and firmware persists the values through MNVDA. The settings influence firmware behavior consumed by networking, SR-IOV, CQE compression, and software parser offload paths.

## Risks
MNVDA payload layouts are bit-precise firmware contracts; wrong header length or parameter index can read/write the wrong nonvolatile item. Some callbacks reuse local `data` pointers after clearing buffers, so pointer placement must remain tied to the current buffer contents. Permanent settings may require reboot or device reset to take full effect. Error paths intentionally convert some read failures to `-EOPNOTSUPP`, which can hide the original firmware error from callers.

## Test/Build Signals
Build coverage requires devlink and mlx5 PF support. Runtime tests should query and set each parameter, validate invalid strings, exercise devices without SR-IOV/per-PF support, check max-VF validation, verify default software parser checksum mode handling, and confirm unregister skips non-PF devices.

# Research: sources/linux/include/linux/mlx5/qp.h

## Purpose

This header defines mlx5 queue-pair states, transport types, work queue element segment layouts, address-vector structures, UMR/signature metadata, queue-pair resource objects, and small helper functions. It is a core ABI and data-plane layout header for mlx5 RDMA/Ethernet queue-pair operations.

## Important APIs/Data Structures

- `enum mlx5_qp_optpar`, `enum mlx5_qp_state`, and transport-type enums define QP modify masks, lifecycle states, and service types such as RC, UC, UD, XRC, DCI/DCT, raw Ethernet/IP, PTP, and UMR.
- WQE constants define control flags, data segment size, WQE basic block size, maximum WQE size, fencing modes, inline flags, DIF/signature sizes, and copy masks.
- Segment structures include `mlx5_wqe_ctrl_seg`, `mlx5_wqe_eth_seg`, `mlx5_wqe_data_seg`, `mlx5_wqe_raddr_seg`, atomic/masked atomic segments, datagram/address-vector segments, UMR control, inline data, signature/PSV segments, KLM/KSM/MTT translation entries, stride-block entries, and flow/header-modify update segments.
- `struct mlx5_av`, `struct mlx5_base_av`, and `struct mlx5_ib_ah` describe mlx5 address handles and include RoCE/IB addressing fields.
- `struct mlx5_core_qp` is the core QP resource wrapper with common resource data, event callback, QPN, debug pointer, PID, and UID. `struct mlx5_core_dct` embeds it and adds a drained completion.
- `mlx5_debug_qp_add()` and `mlx5_debug_qp_remove()` manage debug registration.
- Inline helpers convert `ib_ah` to `mlx5_ib_ah`, stringify QP type/state, and select the default timestamp format.

## Control Flow

The header supports several flows. WQE construction begins with a control segment that encodes opcode, WQE index, QPN, data segment count, completion/event behavior, and an immediate/general ID trailer, followed by operation-specific segments. QP lifecycle code uses state enums and optional-parameter masks to move resources through reset, init, ready-to-receive, ready-to-send, drain, error, or suspended states. Debug registration follows QP allocation and is removed before destruction. Timestamp selection checks RoCE state and capability fields to choose default or free-running timestamp format.

## Dependencies

The file includes `<linux/mlx5/device.h>` and `<linux/mlx5/driver.h>`. It depends on kernel endian types, `struct_group`, `container_of`, completions, IB address-handle types, mlx5 capability macros, resource-common structures, and timestamp constants.

## Integration Points

This header is a shared contract between mlx5 core, mlx5 RDMA, Ethernet send paths, UMR/memory-registration paths, IPsec/MACsec metadata users, and debug/resource tracking. The segment layouts integrate directly with hardware doorbells and firmware command queues. Address-vector structures bridge InfiniBand/RoCE addressing to mlx5 WQEs.

## Risks

WQE and segment layouts are hardware ABI; padding, endianness, and field sizes must not drift. Data segment counts are in 16-byte units, so incorrect sizing can corrupt WQEs. QP state/type string helpers must be kept aligned with enum additions for diagnostics. Timestamp selection depends on correct capability interpretation. The `to_mah()` helper assumes the passed `ib_ah` is embedded in `struct mlx5_ib_ah`.

## Test/Build Signals

Compilation validates type visibility and struct layout syntax. Data-plane validation should include WQE construction tests, QP state transition tests, debug-resource registration coverage, RDMA send/receive traffic, raw Ethernet WQE paths, UMR/signature operations, and timestamp-format behavior with RoCE and non-RoCE devices.

# Research: sources/linux/include/linux/mlx5/device.h

## Purpose
This header defines broad mlx5 hardware-device ABI helpers: generated IFC bitfield access macros, command/init segment layouts, capability constants, event enums and EQE layouts, opcode values, memory-key permissions, UMR alignment, page-fault records, and health-buffer state.

## Important APIs/Data Structures
Key macros include `MLX5_SET`, `MLX5_GET`, 16/64-bit variants, array setters, byte/field-size helpers, and big-endian getters. Important enums cover inline modes, CQ states, permissions, PCIe controls, memory-key masks, events, driver events, RoCE versions, opcodes, set-port modifiers, bandwidth units, ODP caps, and reset states. Structures include TLS WQE parameter segments, `mlx5_odp_caps`, `mlx5_cmd_layout`, `health_buffer`, `mlx5_init_seg`, and many `mlx5_eqe_*` payloads.

## Control Flow
Most logic is macro-based field packing/unpacking into firmware command buffers generated from `mlx5_ifc`. Device initialization reads/writes the init segment and command queue layout. Event handlers decode `mlx5_event` type/subtype and interpret the matching EQE union payload.

## Dependencies
It includes types, RDMA verbs, mlx5 IFC definitions, and bitfield helpers. It requires host endianness macros and uses build-time layout assertions.

## Integration Points
The header is foundational for mlx5 core commands, RDMA/Ethernet WQEs, EQ handling, health monitoring, page-fault/ODP handling, RoCE, TLS offload, UMR, and port configuration.

## Risks
The bitfield macros depend on generated structure layouts and big-endian firmware command formats. Wrong field type, offset, or size silently corrupts command buffers unless caught by build assertions.

## Test/Build Signals
Build signals include `BUILD_BUG_ON` layout checks and host-endianness selection. Runtime signals include successful command execution, event decoding, health-buffer interpretation, page request/fault handling, and correct WQE opcode behavior.

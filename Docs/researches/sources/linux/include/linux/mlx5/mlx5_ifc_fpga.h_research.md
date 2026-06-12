# Research: sources/linux/include/linux/mlx5/mlx5_ifc_fpga.h

## Purpose

This header describes the Mellanox mlx5 FPGA command-interface bit layouts used to query capabilities, control FPGA operations, report FPGA errors, access FPGA registers, and create/modify/query/destroy FPGA queue pairs. It is a hardware contract header: the structures are packed as arrays of bit-width fields (`u8 field[0xN]`) rather than ordinary C values, matching mlx5 firmware command mailbox formats.

## Important APIs/Data Structures

- `struct mlx5_ifc_fpga_shell_caps_bits` and `struct mlx5_ifc_fpga_cap_bits` expose FPGA identity, image version/date/time, shell capability bits, DDR/control-region addresses, sandbox product metadata, and maximum FPGA QP message sizing.
- `enum MLX5_FPGA_CTRL_OPERATION_*` and `struct mlx5_ifc_fpga_ctrl_bits` define control operations such as load, reset, flash selection, sandbox bypass, and sandbox reset.
- `enum MLX5_FPGA_ERROR_EVENT_SYNDROME_*` and `struct mlx5_ifc_fpga_error_event_bits` encode asynchronous FPGA error syndromes.
- `MLX5_FPGA_ACCESS_REG_SIZE_MAX` and `struct mlx5_ifc_fpga_access_reg_bits` define a variable-length register access payload with an address, size, and byte data array.
- FPGA QP state/type/service enums and `struct mlx5_ifc_fpga_qpc_bits` define FPGA queue-pair context fields: state, traffic class, VLAN/P_Key, PSNs, remote QPN/MAC/IP, and local FPGA MAC/IP.
- Command input/output layouts cover create, modify, query, and destroy operations for FPGA QPs and include embedded `mlx5_ifc_fpga_qpc_bits` contexts.

## Control Flow

The exposed command flow is firmware driven. A driver builds a command mailbox matching one of the `*_in_bits` layouts, passes it to the mlx5 command executor, and interprets the corresponding `*_out_bits` layout. FPGA control first writes an operation to `mlx5_ifc_fpga_ctrl_bits`, then consumes status and operational flash-selection fields. FPGA QP setup follows the normal resource lifecycle: create a QP context, query or modify it as needed, and destroy it when no longer needed.

## Dependencies

The header relies on mlx5 IFC conventions and integer typedefs such as `u8`. It does not include other headers directly in this file, so consumers must include it in a context where mlx5 command headers and fixed-width kernel integer types are available. The command-context structures implicitly depend on firmware definitions for opcodes and general command headers used elsewhere in mlx5 IFC headers.

## Integration Points

This file integrates with mlx5 FPGA support code that needs firmware-compatible bit offsets. Its structures are intended for use with mlx5 field accessor macros and command mailbox allocation helpers. FPGA capability queries feed feature discovery; control operations integrate with administrative FPGA management; QP contexts connect FPGA networking/data-plane resources to the broader mlx5 queue-pair model.

## Risks

The primary risk is layout drift: every reserved field and bit width must match firmware documentation. Using ordinary C field access would be incorrect because the structures represent bit arrays, not native endian scalar fields. Variable-length data in `mlx5_ifc_fpga_access_reg_bits` also requires careful allocation sizing and validation against `MLX5_FPGA_ACCESS_REG_SIZE_MAX`. Incorrect QP state transitions or PSN/address fields can produce firmware errors or broken FPGA data paths.

## Test/Build Signals

Build coverage should catch missing type definitions and syntax issues when FPGA-related mlx5 code includes this header. More meaningful validation requires command mailbox size checks, firmware command tests, and runtime capability/control/QP lifecycle exercises on mlx5 devices with FPGA support. Error-event handling should be tested with synthetic or hardware-generated FPGA syndromes.

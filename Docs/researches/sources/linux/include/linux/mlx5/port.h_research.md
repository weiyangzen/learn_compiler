# Research: sources/linux/include/linux/mlx5/port.h

## Purpose

This header declares mlx5 port capability, link-mode, module, auto-negotiation, EEPROM, MTU, and IB port query APIs. It is the public mlx5 core interface for code that needs to inspect or modify physical port attributes.

## Important APIs/Data Structures

- `enum mlx5_beacon_duration` defines beacon off and infinite duration values.
- `enum mlx5_module_id` identifies pluggable module types such as SFP, QSFP, QSFP+, QSFP28, and DSFP.
- `enum mlx5_an_status` reports auto-negotiation availability, completion, failure, and link up/down states.
- I2C and EEPROM constants define low/high I2C addresses and page lengths for module EEPROM access.
- `enum mlx5e_link_mode` and `enum mlx5e_ext_link_mode` enumerate legacy and extended Ethernet link modes from 100M/1G through high-speed 800G/1600G variants.
- `enum mlx5e_connector_type` and `enum mlx5_ptys_width` describe connector and lane-width encodings.
- `MLX5E_PROT_MASK()` and `MLX5_GET_ETH_PROTO()` help build protocol masks and select extended versus legacy PTYS fields.
- Declared APIs include `mlx5_set_port_caps()`, `mlx5_query_port_ptys()`, `mlx5_query_ib_port_oper()`, MTU query helpers, and `mlx5_query_port_vl_hw_cap()`.

## Control Flow

Consumers query PTYS or IB operational state by passing a device, local port, and plane index, then decode returned protocol masks using the enumerations and helper macros. Capability updates flow through `mlx5_set_port_caps()`. MTU and VL hardware capability helpers provide narrower query paths for common port properties.

## Dependencies

The file includes `<linux/mlx5/driver.h>` for `struct mlx5_core_dev` and mlx5 capability/accessor infrastructure. `MLX5_GET_ETH_PROTO()` depends on `MLX5_GET()` and on register layout names provided by mlx5 IFC headers.

## Integration Points

This header integrates with mlx5 Ethernet link reporting, ethtool capability conversion, module/EEPROM handling, InfiniBand port state queries, and port configuration flows. The link-mode enums are important translation points between firmware PTYS bits and Linux networking-visible link modes.

## Risks

Link-mode enum values are firmware ABI values; changing or reordering them would break protocol mask decoding. Extended and legacy PTYS fields must be selected consistently via the `ext` argument. New hardware speeds require coordinated additions across enums, user-facing translators, and tests. Port and plane indexing must match the device topology.

## Test/Build Signals

Build signals include successful inclusion with mlx5 driver definitions and no enum/macro conflicts. Runtime signals include PTYS query decoding for legacy and extended speeds, MTU query correctness, port capability set error handling, and module/connector reporting on devices with different transceiver types.

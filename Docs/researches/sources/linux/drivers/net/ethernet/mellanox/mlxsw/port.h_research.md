# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/port.h

## Purpose
`port.h` provides shared `mlxsw` port constants and small enums used by bus and driver code. It centralizes MTU, frame overhead, SWID, CPU port, and admin/operational state values.

## Important APIs/Data Structures
- `MLXSW_PORT_MAX_MTU` sets the maximum port MTU to 10 KiB.
- `MLXSW_PORT_ETH_FRAME_HDR` accounts for Ethernet, VLAN, and FCS overhead.
- SWID constants define disabled port, all-SWIDs, InfiniBand, and Ethernet SWID types.
- `MLXSW_PORT_CPU_PORT` identifies the CPU port as local port zero.
- `enum mlxsw_port_admin_status` defines up, down, up-once, and disabled states.
- `enum mlxsw_reg_pude_oper_status` defines operational up, down, and failure states.

## Control Flow
The header contains no runtime control flow. It provides symbolic constants consumed by other translation units.

## Dependencies
It includes Linux types and assumes Ethernet constants such as `ETH_HLEN`, `VLAN_HLEN`, and `ETH_FCS_LEN` are available through the include environment of consumers.

## Integration Points
`pci.c` uses `MLXSW_PORT_MAX_MTU` to size RX scatter/gather requirements. Other mlxsw drivers use the SWID and status enums when programming ports and decoding port state events.

## Risks
Changing MTU or header constants affects DMA buffer sizing and port validation. Status enum values must match firmware register ABI. CPU port and special SWID constants are protocol-level identifiers and should remain stable.

## Test/Build Signals
Build signal is successful inclusion from bus and port-management code. Runtime signal is consistent port state interpretation and RX buffer sizing that supports the advertised maximum MTU.

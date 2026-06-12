# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/port.c

## Purpose
This file centralizes mlx5 port register access and port-facing helpers: link state, MTU, module EEPROM, pause/PFC/DCB/ETS settings, WOL, FCS checks, PPS pins, trust state, DSCP-to-priority mapping, and link-mode/speed conversion.

## Important APIs/Data Structures
The fundamental API is `mlx5_access_reg()`, wrapped by `mlx5_core_access_reg()`. Major public helpers include PTYS/admin/MTU functions, module EEPROM readers, pause/PFC/DCB/ETS setters and getters, WOL accessors, timestamp-pin accessors, trust-state accessors, DSCP mapping, `mlx5_port_query_eth_proto()`, `mlx5_ptys_ext_supported()`, `mlx5_port_ptys2info()`, `mlx5_port_info2linkmodes()`, `mlx5_port_oper_linkspeed()`, `mlx5_port_max_linkspeed()`, and `mlx5_query_mpir_reg()`. `struct mlx5_reg_pcap` models PCAP register writes, while static `mlx5_link_info` arrays translate PTYS protocol bits into speed and lane counts.

## Control Flow
Most functions construct an mlx5 register input buffer, set local port and target fields, call `mlx5_core_access_reg()`, and decode output fields. EEPROM reads first discover the module number, read module ID, translate SFP/QSFP offsets into I2C/page/offset parameters, cap reads to MCIA transfer size and page boundaries, then copy returned bytes. Link speed helpers query PTYS, choose legacy or extended link tables, scan advertised or operational bits, and compute speeds or masks.

## Dependencies
The file depends on firmware register definitions (`MLX5_REG_*`), command execution through access-register opcodes, mlx5 port constants, Linux allocation helpers, bitmap helpers, and exported mlx5 capability macros such as PCAM and general capabilities.

## Integration Points
Ethernet netdev, ethtool, DCBNL, PTP, devlink, and RDMA-facing code use these helpers to translate user-visible settings into firmware registers. `mlx5_toggle_port_link()` is intended after port register changes that require link renegotiation.

## Risks
Register layouts are strict; wrong field selection can silently program the wrong feature. EEPROM paging is easy to break across SFP/QSFP formats and MCIA size limits. Some helpers ignore errors by design or return defaults when capabilities are absent, so callers must distinguish unsupported features from successful reads. In `mlx5_query_mtppse()`, decoded values are read from the input buffer rather than the output buffer, which is a notable code-review risk.

## Test/Build Signals
Build coverage should include users of exported GPL symbols. Runtime checks should exercise port admin transitions, MTU changes, module EEPROM page reads, DCB/PFC/ETS round trips, extended and legacy PTYS speed tables, WOL, FCS capability fallback, DSCP mapping, and PTP pin reads.

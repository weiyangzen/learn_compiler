# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_ethtool.c

## Purpose
This file implements Spectrum port ethtool operations and speed/link-mode translation tables. It reports driver and firmware information, link extended state, pause parameters, hardware statistics, module EEPROM data, FEC settings, RMON stats, reset handling, and link ksettings. It also provides ASIC-generation-specific PTYS translation ops for Spectrum-1 and Spectrum-2 style speed encodings.

## Important APIs and Data Structures
`mlxsw_sp_port_ethtool_ops` is the central exported ethtool operation table. It connects callbacks for driver info, strings/statistics, pause get/set, link ksettings get/set, module info/EEPROM, FEC get/set, RMON stats, reset, and link extended state.

Statistics are described by arrays of `struct mlxsw_sp_port_hw_stats` and `struct mlxsw_sp_port_stats`, including base IEEE counters, RFC 2863/2819/3635 counters, extended counters, discard counters, per-priority counters, per-TC counters, and transceiver overheat statistics. Link extended state uses `struct mlxsw_sp_ethtool_link_ext_state_opcode_mapping` to translate PDDR troubleshooting opcodes into ethtool state/substate fields.

Speed translation is split by generation. `struct mlxsw_sp1_port_link_mode` maps legacy PTYS protocol bits to ethtool bits and speeds. `struct mlxsw_sp2_port_link_mode` maps extended PTYS bits to multiple ethtool link-mode bits, speed, lane width, and supported port widths. `mlxsw_sp1_port_type_speed_ops` and `mlxsw_sp2_port_type_speed_ops` export the generation-specific conversion functions.

## Control Flow
Basic ethtool reads pull cached driver/port state or query registers. Link extended state returns no data when carrier is up, otherwise queries PDDR troubleshooting information and maps the status opcode. Pause set rejects PFC conflicts and pause autonegotiation, recalculates port headroom through shared-buffer helpers, writes PFCC, updates cached pause state, and restores original headroom on failure.

Statistics reporting first emits strings in the same order used by data collection. Data collection queries PPCNT pages for grouped hardware counters, converts cell-based counters to bytes where marked, asks PTP ops for PTP stats, and appends transceiver stats from core environment helpers. RMON callbacks expose selected histogram ranges and aggregate counts.

Link ksettings query uses PTYS to obtain capability, admin, and operational protocol masks, then delegates to the selected `port_type_speed_ops` to fill supported, advertising, speed, duplex, lanes, and autoneg data. Setting link ksettings converts requested advertising or speed/lanes back to PTYS admin masks, validates against capabilities, and writes the PTYS register.

## Dependencies
The file depends on `reg.h` for PPCNT, PTYS, PDDR, PFCC, MCIA, PMAOS, and related register helpers; `core.h` for bus/device data; `spectrum.h` for port state, PTP ops, headroom helpers, and generation-specific speed ops; and `core_env.h` for module environment counters. It uses standard ethtool, netdevice, link-mode bitmap, and FEC APIs.

## Integration Points
Spectrum port creation attaches `mlxsw_sp_port_ethtool_ops` to netdevs. Buffer/headroom code is used by pause configuration. DCB PFC state is checked before enabling pause. PTP support contributes stats through `mlxsw_sp->ptp_ops`. Module EEPROM and reset flows integrate with core environment and module-control registers. The generation-specific speed ops are selected by the broader Spectrum device/port type setup.

## Risks
The stats string order and stats data order must remain exactly aligned, including PTP and transceiver stats. Link-mode translation tables are large and easy to under-specify; an incorrect mask can advertise unsupported speeds or reject valid lane combinations. Pause and PFC mutual exclusion depends on both ethtool and DCB paths. FEC and module EEPROM operations depend on module availability and register semantics.

The source snapshot contains some duplicated-looking initializer lines, such as a repeated getter in the RFC 2819 stats table and a repeated `.ptys_proto_cap_masked_get` entry in the Spectrum-1 speed ops table. These should be verified by compilation.

## Test and Build Signals
Build should catch duplicate initializers, missing ethtool constants, and generation-specific table issues. Runtime signals include `ethtool -i`, `ethtool -S`, `ethtool -a/-A`, `ethtool -ksettings`/link-mode changes, FEC get/set, module EEPROM reads, RMON queries, and link-down extended-state reporting all behaving consistently with hardware state.

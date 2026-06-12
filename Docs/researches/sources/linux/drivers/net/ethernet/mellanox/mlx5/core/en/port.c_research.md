# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/port.c

## Purpose
Provides mlx5e Ethernet port register helpers for autoneg/link mode programming, link speed query, port buffer/shared-buffer register access, priority-to-buffer mapping, and FEC capability/configuration.

## Important APIs/Data Structures
Public functions query/set PTYS autoneg/admin proto fields, query link speed, query/set PBMC, query/set SBPR/SBCM, query/set PPTB priority-to-buffer mapping, test FEC policy support, get active/configured FEC, and set FEC policy. `enum mlx5e_fec_supported_link_mode` maps PPLM FEC fields across link speeds.

## Control Flow
Most helpers allocate or stack-build firmware register buffers, set `local_port`, fill requested fields, and call `mlx5_core_access_reg()`. Link speed queries extended PTYS first and falls back to legacy when needed. FEC getters read PPLM, iterate supported link-mode fields gated by PCAM features, and return active/configured policy. FEC setter validates caps, remaps RS policy for high per-lane speeds, writes supported fields, and resets unsupported fields to auto.

## Dependencies
Depends on `port.h`, mlx5 PTYS/PBMC/SBPR/SBCM/PPTB/PPLM register layouts, firmware capability macros, and kernel ethtool speed/FEC constants through surrounding mlx5 headers.

## Integration Points
`port_buffer.c` uses PBMC/SBPR/SBCM/PPTB helpers for DCB/PFC buffer configuration. Ethtool and link settings code outside this subset use PTYS/FEC helpers.

## Risks
Register writes preserve or zero specific fields differently; PBMC/PPTB paths query before set to avoid clobbering state. FEC policy mapping changes by link-mode generation, so capability iteration must stay synchronized with firmware field definitions. Some helper errors result in fallback speed assumptions in callers.

## Test/Build Signals
Runtime validation includes ethtool link mode/autoneg/FEC operations, DCB buffer changes, and link-speed queries. Build failures indicate register layout or capability macro changes.

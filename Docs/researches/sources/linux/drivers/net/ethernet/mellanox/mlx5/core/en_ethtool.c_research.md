# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_ethtool.c

## Purpose

`en_ethtool.c` is the main ethtool operations implementation for the mlx5 Ethernet netdev. It translates kernel ethtool requests into mlx5e channel parameters, RSS state, link-mode registers, port features, firmware actions, statistics queries, and private driver flags. The file exports `mlx5e_ethtool_ops`, plus helper APIs used by other mlx5e profiles to share driver-info, ring, channel, coalesce, link, RSS, timestamp, and flash handling.

## Important APIs and Data Structures

- `const struct ethtool_ops mlx5e_ethtool_ops`: the netdev-facing dispatch table. It wires standard ethtool callbacks for driver info, link settings, strings/stats, rings, channels, coalescing, RSS/RXFH, RXNFC, tunables, pause, timestamping, WoL, module EEPROM, firmware flashing, private flags, self-test, FEC, and IEEE stats.
- `struct ptys2ethtool_config`: per-PTYS-link-mode bitmap mapping from Mellanox port protocol bits to ethtool supported and advertised link modes. `ptys2legacy_ethtool_table` and `ptys2ext_ethtool_table` cover legacy and extended PTYS modes.
- `struct pflag_desc mlx5e_priv_flags[]`: private flag descriptors with names, parameter flags, and setter callbacks for CQE moderation, RX CQE compression, striding RQ, checksum behavior, MPWQE modes, and TX port timestamping.
- `struct mlx5e_params`, `struct mlx5e_channels`, `struct mlx5e_rx_res`, `struct mlx5_core_dev`, and `struct net_device` are the main state holders mutated or queried through this file.
- Public helpers such as `mlx5e_ethtool_get_drvinfo`, `mlx5e_ethtool_set_ringparam`, `mlx5e_ethtool_set_channels`, `mlx5e_ethtool_get_coalesce`, `mlx5e_ethtool_set_coalesce`, `mlx5e_ethtool_get_link_ksettings`, `mlx5e_ethtool_get_ts_info`, and `mlx5e_ethtool_flash_device` provide reusable logic under the netdev wrappers.

## Control Flow

Initialization starts outside this file by assigning `mlx5e_ethtool_ops` to a netdev and by calling `mlx5e_build_ptys2ethtool_map()` so PTYS register bits can be converted to ethtool link bitmaps. Most netdev callbacks immediately derive `struct mlx5e_priv *priv = netdev_priv(dev)` and delegate to an internal `mlx5e_ethtool_*` helper.

Read-only paths gather state from driver parameters and firmware. Driver info formats the mlx5 firmware revision and bus name. String and stats callbacks delegate to the mlx5e stats subsystem. Link settings query the PTYS register, detect whether extended link modes are in use, fill supported/advertising/lp-advertising bitmaps, derive speed/lanes/duplex/autoneg, merge pause and FEC advertisement, and tolerate FEC-query failure without failing the whole link-settings read.

Mutation paths are serialized with `priv->state_lock` when they affect live channels or RSS state. Ring parameter changes validate minimum queue sizes, compute log sizes, validate the resulting `mlx5e_params`, and use `mlx5e_safe_switch_params()` to replace channel parameters. Channel count changes also reject incompatible states such as XOR8 RSS over the supported channel limit, RXFH table-size changes after user RSS configuration, active HTB offload, and MQPRIO channel mode; if ARFS is active, it is disabled before the switch and re-enabled afterward. Coalesce changes validate device capabilities and hardware limits, update DIM mode and CQ moderation, touch live CQs when possible, and then switch stored params.

RSS paths expose key and indirection sizes, get/set the default RSS context, and create/modify/remove per-context RXFH state via `mlx5e_rx_res_rss_*`. The file also bridges ethtool RXNFC and RXFH field operations to `en_fs_ethtool.c` helpers (`mlx5e_ethtool_get_rxnfc`, `mlx5e_ethtool_set_rxnfc`, `mlx5e_ethtool_get_rxfh_fields`, `mlx5e_ethtool_set_rxfh_fields`).

Port feature paths translate ethtool input into firmware register operations: link settings become PTYS admin bits followed by link toggle, pause settings become port pause configuration, FEC uses port FEC helpers, WoL uses mlx5 firmware WoL mode conversions, module EEPROM reads use module-info/page APIs, and flash delegates to the mlx5 firmware flashing API.

## Dependencies

- Linux ethtool/netdev APIs: `struct ethtool_ops`, link mode bitmaps, RSS/RXFH/RXNFC structs, module EEPROM structs, tunables, private flags, and netlink extack diagnostics.
- mlx5 core firmware/register helpers: PTYS queries and updates, port pause/FEC, module EEPROM, CQ moderation, device capabilities, link toggling, firmware flashing, WoL, and clock/timestamp helpers.
- mlx5e subsystems: channels, params validation/switching, DIM, RX resources/RSS, flow steering RXNFC hooks, stats, self-test, PTP, port helpers, XDP/MPWQE state, and feature updates.
- Synchronization relies mainly on `priv->state_lock`; some feature updates additionally use netdev locking or netdev feature refresh APIs.

## Integration Points

- `mlx5e_ethtool_ops` is consumed by netdev registration so user-space `ethtool` commands enter this file.
- `en_fs_ethtool.c` supplies RXNFC rule management and per-flow RSS hash-field control invoked through this file's callbacks.
- `en_fs.c` and ARFS interact indirectly when channel changes require ARFS disable/enable and when RXNFC rules target RX resources.
- Channel and queue changes integrate with `mlx5e_safe_switch_params()`, live CQ moderation helpers, netdev feature recalculation, HTB/MQPRIO selectors, and RX resources.
- Firmware-facing link, FEC, pause, module, WoL, and flash operations integrate this netdev interface with mlx5 core device management.

## Risks

- Many setters modify live hardware state; missing `state_lock` coverage or inconsistent parameter snapshots could leave software state and programmed CQs/RSS contexts out of sync.
- Link-mode conversion is table-driven and split between legacy and extended PTYS formats. New firmware link modes require updating the mapping tables and validation logic or ethtool will report or program them incorrectly.
- Channel-count changes are constrained by RSS table sizing, XOR8 hash limits, HTB offload, MQPRIO, and ARFS; regressions here can break traffic distribution or queue-to-qdisc assumptions.
- Coalesce changes partially update live CQs before parameter switching. Error handling must preserve coherent DIM state if one direction succeeds and another fails.
- Private flags can trigger channel reopen/switch behavior and hardware feature changes; unsupported combinations with XDP, striding RQ, CQE compression, or timestamping are a common compatibility risk.
- RXFH context management must destroy partially initialized RSS contexts on failure and preserve user-visible RSS configuration across channel changes.
- Firmware queries can fail or be unsupported depending on device generation and capability bits; callbacks must consistently return `-EOPNOTSUPP`, `-EINVAL`, or soft-fail behavior expected by ethtool.

## Test/Build Signals

- Build coverage should include `CONFIG_MLX5_CORE_EN`, ethtool netlink support, and feature combinations that enable RXNFC/RSS, PTP, FEC, WoL, module EEPROM, and private flags.
- Runtime checks should exercise `ethtool -i`, `-S`, `-g/-G`, `-l/-L`, `-c/-C`, per-queue coalesce, `-k/-K` interactions that affect TCP data split/GRO HW, `-x/-X`, RSS contexts, `-n/-N`, `-s`, `--show-fec/--set-fec`, pause, module EEPROM, WoL, and flash error paths.
- Negative tests should cover unsupported capabilities, invalid ring sizes, channel count zero, RXFH-configured table-size changes, XOR8 over channel limit, unsupported link advertisements, invalid RXNFC flow masks, out-of-range FEC/coalesce values, and module EEPROM page errors.
- Useful integration signals are absence of WARNs during channel reopen, preserved RSS/RXNFC behavior after parameter changes, correct extack messages for rejected netlink ethtool requests, and clean firmware error propagation.

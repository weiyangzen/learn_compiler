# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.c

## Purpose
Implements the Atlantic driver's `ethtool_ops` surface: register dumps, link settings, statistics, RSS, RX flow classification, interrupt coalescing, WoL, timestamping, EEE, pause, ring sizing, private loopback flags, PHY tunables, and module EEPROM access.

## Important APIs/Data Structures
The exported object is `const struct ethtool_ops aq_ethtool_ops`. Static string tables define base stats, per-queue RX/TX stats, optional MACsec stats, and private flag names. Helper functions call `aq_nic_*`, `aq_ptp_*`, `aq_macsec_*`, firmware ops, and hardware ops. SFF-8472 constants support optical module EEPROM probing.

## Control Flow
Ettool callbacks obtain `aq_nic_s` from `netdev_priv`. Getter paths format driver info, statistics, strings, RSS parameters, ring/coalesce settings, timestamp capabilities, and module data. Setter paths validate user requests, update `aq_nic_cfg_s`, and delegate to NIC/firmware/hardware operations. Some changes restart the netdev, such as ring resizing or DMA network loopback. RX NFC commands route to `aq_filters.c`.

## Dependencies
Depends on Linux ethtool/linkmode/PTP APIs and Atlantic modules: NIC core, vectors/rings, PTP, filters, MACsec, and main open/close helpers. Firmware callbacks are protected with `fwreq_mutex` for EEE, renegotiation, and flow control.

## Integration Points
Attached to each netdev by `aq_ndev_alloc`. It exposes driver internals to userspace `ethtool`, and shares stats layout with queue/vector/PTP/MACsec producers.

## Risks
Stats count and string generation must remain exactly aligned with data filling. Runtime feature checks must guard optional firmware/hardware callbacks. Restarting devices from ethtool setters can fail and leave partially updated config. Module EEPROM fallback from firmware to hardware must preserve error semantics.

## Test/Build Signals
Exercise `ethtool -i`, `-S`, `-k/-K`, `-c/-C`, `-g/-G`, `-l`, RSS commands, RX NFC commands, WoL, EEE, pause, private flags, timestamp info, and module EEPROM on supported fibre hardware. Build should cover MACsec/PTP on and off.

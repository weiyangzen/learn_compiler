# Research: sources/linux/drivers/net/ethernet/ti/cpsw_new.c

## Purpose
`cpsw_new.c` is the switchdev-capable CPSW platform driver for `ti,cpsw-switch` compatible devices. It creates per-port netdevs, supports runtime switching between dual-MAC and bridge switch mode through devlink, registers netdevice and switchdev notifiers, and shares CPDMA, ALE, sliver, CPTS, XDP, ethtool, and TC code with the legacy driver.

## Important APIs/Data Structures
- `struct cpsw_devlink` stores the `struct cpsw_common *` behind devlink.
- `enum cpsw_devlink_param_id` defines runtime driver params `switch_mode` and `ale_bypass`.
- `cpsw_is_switch_en(cpsw)` returns `!cpsw->data.dual_emac`, making `dual_emac` the inverse of switch mode.
- `cpsw_netdev_ops` includes switchdev-specific port naming and parent-ID hooks in addition to common netdev operations.
- `cpsw_ethtool_ops` delegates to shared ethtool helpers and identifies the driver as `"cpsw-switch"`.
- Netdevice notifier logic handles bridge upper link/unlink and offload forward-mark updates.

## Control Flow
- Probe allocates `cpsw_common` and two slave containers, maps registers, fetches named IRQs, enables runtime PM, parses `ethernet-ports` DT children, initializes common hardware, derives wrapper register base, creates initial CPDMA channels, creates per-port netdevs, requests IRQs, registers switchdev/netdevice notifiers and devlink, then registers ports.
- `cpsw_create_ports` allocates one netdev per enabled DT port, initializes `cpsw_priv` with `emac_port = port_id`, sets VLAN/TC/XDP features, and attaches shared NAPI to the first created netdev.
- `cpsw_ndo_open` initializes host/slave ports on first use, creates XDP RX queues, fills RX descriptors, registers CPTS, enables NAPI/IRQs, restores VLAN/QoS/flower state, starts CPDMA, and increments `usage_count`.
- RX completion decodes CPDMA source port into a per-port netdev, runs XDP, sets `skb->offload_fwd_mark`, handles VLAN encapsulation/timestamps, and requeues page-pool pages.
- Devlink `switch_mode` toggling temporarily enables ALE bypass, clears ALE, initializes host-port mode, rewrites per-port VLANs/default entries, adjusts minimum TX packet length, flips `data.dual_emac`, then disables bypass.
- Bridge `NETDEV_CHANGEUPPER` events offload or unoffload ports and keep `br_members`, `hw_bridge_dev`, and per-port `offload_fwd_mark` consistent.

## Dependencies
- Uses listed shared headers and implementations: `cpsw.h`, `cpsw_ale.h`, `cpsw_priv.h`, `cpsw_sl.h`, and `cpsw_switchdev.h`.
- Relies on Linux switchdev, devlink, bridge, PHY, runtime-PM, XDP/page-pool, platform, device-tree, and networking APIs.
- Uses CPDMA and CPTS external local components through `davinci_cpdma.h` and `cpts.h`.

## Integration Points
- `cpsw_port_dev_check` is exported for `cpsw_switchdev.c` and only returns true for CPSW switch-mode ports.
- `cpsw_register_notifiers` combines this file's netdevice notifier with switchdev notifiers from `cpsw_switchdev.c`.
- Devlink `ale_bypass` writes ALE control state and updates `offload_fwd_mark` behavior.
- `cpsw_set_channels_common` receives this file's RX handler so channel resizing preserves switchdev RX demultiplexing.
- `ndo_get_port_parent_id` exposes a common random `base_mac` as the switch identity for all ports.

## Risks
- Switch mode changes while interfaces are up rewrite hardware forwarding state under RTNL; missing ALE or VLAN restoration can interrupt traffic.
- `data.dual_emac` is an inverted mode flag, so mode conditionals are easy to misread.
- Bridge offload is limited to a single bridge master; linking CPSW ports to different bridges returns `-EOPNOTSUPP`.
- Disabled DT ports are skipped, but many loops assume `cpsw->data.slaves` entries and must tolerate missing `ndev`.
- RX uses source-port status to select `cpsw->slaves[--port].ndev`; invalid or unexpected hardware status would dereference a missing port.

## Test/Build Signals
- Build with switchdev, devlink, bridge VLAN filtering, XDP, TC, PHY, and optional CPTS support.
- Runtime probe should log `"initialized"` with `hw_ver`, and each open logs mode `"switch"` or `"dual_mac"`.
- Test per-port registration, bridge enslave/release, devlink `switch_mode` and `ale_bypass`, VLAN-aware bridge operations, FDB/MDB offload, XDP attach/redirect/TX, ethtool channel changes, suspend/resume, and disabled-port DT configurations.

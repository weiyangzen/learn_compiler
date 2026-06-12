# Research: sources/linux/drivers/net/wireless/virtual/mac80211_hwsim.c

## Purpose
`mac80211_hwsim.c` implements the Linux mac80211 software radio simulator. It registers one or more fake `ieee80211_hw` radios, advertises realistic 2.4 GHz, 5 GHz, 6 GHz, and S1G capabilities, and simulates transmit, receive, scanning, remain-on-channel, beaconing, regulatory behavior, peer measurement, NAN, DFS, and MLO paths. It can run in a perfect in-kernel medium mode or hand frame delivery and TX-status decisions to userspace through generic netlink/`wmediumd`, with an optional virtio transport for virtualized environments.

## Important APIs/Data Structures
- Module parameters include `radios`, `channels`, `paged_rx`, `rctbl`, `support_p2p_device`, `mlo`, `multi_radio`, and `regtest`; these define the initial simulated hardware population and feature shape.
- `struct mac80211_hwsim_data` is the per-radio state holder: hardware pointer, band/channel/rate tables, interface combinations, generated MAC addresses, scan/ROC work, current channel, power-save state, debugfs knobs, pending TX-status queue, radio groups, net namespace group, `wmediumd` port, TSF/beacon timers, statistics, PMSR state, link data, and NAN state.
- `struct mac80211_hwsim_link_data` stores per-link beacon timer metadata for normal and MLO operation.
- Private magic structs for vifs, stations, and channel contexts guard driver-private storage expected by mac80211 callbacks.
- `hwsim_radios` plus `hwsim_radios_rht` track all radios globally by list and permanent-address hash, protected by `hwsim_radio_lock`.
- `hwsim_genl_family`, `hwsim_ops`, policies, and multicast groups implement the `MAC80211_HWSIM` generic netlink control/data plane defined in `mac80211_hwsim.h`.
- `mac80211_hwsim_ops`, `mac80211_hwsim_mchan_ops`, and `mac80211_hwsim_mlo_ops` expose the simulator through mac80211 callback tables.
- Optional virtio state (`hwsim_vqs`, `hwsim_virtio_enabled`) provides a second transport for frame, TX-info, and PMSR report messages.

## Control Flow
Initialization starts in `init_mac80211_hwsim()`: validate module parameters, initialize the radio rhashtable, register per-net state, platform driver, generic netlink family/notifier, optional virtio driver, and hwsim device class, then create the requested initial radios with `mac80211_hwsim_new_radio()`. It also creates a global radiotap monitor netdev for observing simulated traffic.

Radio creation allocates an `ieee80211_hw`, binds a device, sets generated or supplied addresses, configures interface limits and wiphy features, copies channel/rate tables, sets HT/VHT/HE/EHT/UHR capabilities, attaches regulatory/PMSR/NAN/background-radar features, registers the hardware with mac80211, creates debugfs files, inserts the radio into the global list/hash, and multicasts a new-radio event.

TX starts in `mac80211_hwsim_tx()`. The callback chooses the transmit channel from single-channel state, temporary scan/ROC state, NAN discovery-window assumptions, or chanctx/MLO link state; optionally translates MLO addresses; encrypts through mac80211 helpers; checks channel width constraints; stamps probe responses; mirrors traffic to the monitor device; and then either sends a generic-netlink/virtio frame to userspace or calls the in-kernel perfect-medium path.

The in-kernel medium path `mac80211_hwsim_tx_frame_no_nl()` iterates all started radios, filters by group, net namespace group, channel compatibility, power-save state, and destination address, clones the SKB, fills RX status, and injects it with `ieee80211_rx_irqsafe()`. ACK status is synthesized for matching unicast destinations and returned with `ieee80211_tx_status_irqsafe()`.

The userspace medium path `mac80211_hwsim_tx_frame_nl()` builds `HWSIM_CMD_FRAME`, records a cookie in the pending queue, and waits for `HWSIM_CMD_TX_INFO_FRAME` from `wmediumd`/virtio. `hwsim_tx_info_frame_received_nl()` matches the cookie, restores rate/status data, emits optional monitor ACKs, and completes mac80211 TX status. `hwsim_cloned_frame_received_nl()` accepts userspace-delivered frame clones and injects them into the addressed simulated receiver.

Scan, ROC, beacon, and channel-context control flow is asynchronous. Delayed work handles hardware scans and ROC windows, hrtimers generate beacons per link, and chanctx callbacks mainly validate and update state while allowing mac80211 to exercise multi-channel and MLO code.

Netlink control messages create, delete, get, dump, and register radios. Netlink release notifications remove destroy-on-close radios and fall back to perfect-medium mode if the registered userspace medium exits. Per-net exit removes radios owned by the exiting namespace and frees the namespace's simulator group id.

Shutdown reverses initialization through `exit_mac80211_hwsim()`: unregister virtio and netlink paths, delete all radios, destroy the hash table, unregister the monitor netdev, platform driver, and per-net operations.

## Dependencies
- Core kernel facilities: modules, devices/classes, platform driver, debugfs, hrtimers, delayed work, rhashtable, IDA, spinlocks, mutexes, SKBs, rtnetlink, net namespaces, notifier chains, and optional virtio.
- Wireless stack APIs from mac80211/cfg80211/nl80211: `ieee80211_alloc_hw_nm()`, `ieee80211_register_hw()`, `ieee80211_rx_irqsafe()`, `ieee80211_tx_status_irqsafe()`, scan/ROC/beacon helpers, PMSR reporting, regulatory hints, wiphy capabilities, and channel-context interfaces.
- Generic netlink for the userspace medium and radio-management protocol.
- Local protocol declarations in `mac80211_hwsim.h`.

## Integration Points
- mac80211 sees this file as a hardware driver through the selected `ieee80211_ops` table.
- cfg80211/nl80211 users can create/delete/query simulated radios and use normal Wi-Fi interface flows on the registered wiphys.
- Userspace medium simulators such as `wmediumd` register with `HWSIM_CMD_REGISTER`, receive `HWSIM_CMD_FRAME`, return `HWSIM_CMD_TX_INFO_FRAME`, and may deliver cloned RX frames.
- Virtio guests can exchange the same command payloads through `VIRTIO_ID_MAC80211_HWSIM`.
- Debugfs exposes simulation controls for power save, group membership, RX RSSI, DFS radar/background CAC, and incumbent interference simulation.
- The global monitor netdev exposes radiotap-formatted simulated traffic to packet capture tooling.
- Per-net operations isolate simulator groups and `wmediumd` registrations across network namespaces.

## Risks
- The file deliberately exercises many mac80211 features; changes to common TX/RX, channel-context, or capability code can affect unrelated test scenarios.
- Userspace-medium mode relies on pending SKB cookies, bounded queues, and net namespace/portid checks; leaks, stale cookies, or incorrect port validation can break TX status or cross-namespace isolation.
- In-kernel perfect-medium delivery is idealized and may hide problems that only appear with `wmediumd` loss/latency decisions.
- Beacon timers, delayed scan/ROC work, NAN timers, and radio deletion must stay ordered to avoid use-after-free or late callbacks.
- Capability advertisements are intentionally broad. Incorrect HT/VHT/HE/EHT/UHR, MLO, or interface-combination flags can cause mac80211/cfg80211 tests to take paths the simulator does not actually implement.
- Address uniqueness is enforced through the rhashtable; supplied permanent addresses can fail radio creation if they collide.

## Test/Build Signals
- Build requires the mac80211/cfg80211 stack and this driver's Kconfig selection, with optional virtio code compiled only when `CONFIG_VIRTIO` is reachable.
- Compile/link failures usually indicate changed mac80211, cfg80211, nl80211, generic-netlink, or virtio APIs.
- Runtime smoke signals include successful module load, creation of the requested `phy` devices and `hwsim%d` monitor, `iw phy` visibility, radio create/delete through hwsim generic netlink, AP/client association between simulated radios, scan completion, and TX/RX counters moving in debugfs/ethtool stats.
- Userspace-medium validation should include `wmediumd` registration, frame delivery, TX-info callbacks, and fallback to perfect medium after the netlink socket is released.

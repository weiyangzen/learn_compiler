# Research: sources/linux/drivers/net/ieee802154/mac802154_hwsim.c

## Purpose
Software simulator for mac802154 radios. It creates virtual IEEE 802.15.4 PHYs, models directed radio edges with configurable LQI, filters received frames according to PIB settings, and exposes radio/edge management through Generic Netlink.

## Important APIs/Data Structures
- `struct hwsim_phy` stores a simulated `ieee802154_hw`, radio index, RCU-protected PIB, suspend state, directed edge list, and global list node.
- `struct hwsim_pib` contains page, channel, address filter, and filtering level.
- `struct hwsim_edge` points to an endpoint radio and has RCU-protected `struct hwsim_edge_info`, currently carrying LQI.
- `hwsim_ops` implements async transmit, ED, channel, start/stop, promiscuous mode, and address filter callbacks.
- `hwsim_genl_family`, policies, and `hwsim_nl_ops` define the netlink ABI.

## Control Flow
Module init registers the Generic Netlink family, creates a platform device, and registers the platform driver. Probe creates two initial radios and subscribes them to each other. Transmit walks the source radio's directed edge list under RCU, checks page/channel compatibility against endpoint PIBs, copies the skb, applies simulator filtering in `hwsim_hw_receive()`, and injects accepted frames. Netlink commands create/delete radios, dump/get radios and edges, add/delete edges, and update edge LQI; multicast notifications announce new radios.

## Dependencies
- Platform device framework, rtnetlink context, Generic Netlink, RCU, mutexes, skb helpers, and mac802154/cfg802154.
- Local ABI definitions from `mac802154_hwsim.h`.

## Integration Points
- Registers Generic Netlink family `MAC802154_HWSIM` with a `config` multicast group.
- Presents simulated PHYs to mac802154 and exposes topology changes to userspace tools.
- Uses mac802154 control block fields plus PIB filters to approximate hardware receive filtering before calling `ieee802154_rx_irqsafe()`.

## Risks
- The netlink ABI must remain stable with `mac802154_hwsim.h`; enum or attribute changes can break userspace tooling.
- RCU and `hwsim_phys_lock` interact closely when adding/removing radios and edges; freeing edge info or PIB data without the current grace-period pattern risks use-after-free.
- The file contains suspicious duplicated statements: a duplicate `return 0;` in radio deletion and duplicate `.validate` assignment in one netlink op. They should be considered build/review signals if this subset is compiled.
- Filtering is only a simulator approximation; it deliberately omits full radio behavior and relies on mac802154 to catch some cases later.

## Test/Build Signals
- Build with MAC802154 hwsim support and Generic Netlink enabled.
- Runtime signals include two initial radios, successful netlink radio dump, edge creation/deletion and LQI updates, multicast notifications, promiscuous filtering changes, and packet delivery only over matching channel/page directed edges.

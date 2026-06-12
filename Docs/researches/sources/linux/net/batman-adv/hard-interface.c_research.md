# Research: sources/linux/net/batman-adv/hard-interface.c

## Purpose
Manages physical or lower "hard" interfaces used by a batman-adv mesh interface. It tracks eligible netdevices, handles netdevice notifier events, enslaves/releases lower devices, activates/deactivates interfaces, selects the primary interface, evaluates WiFi/MTU/headroom properties, and suppresses unnecessary broadcasts.

## Important APIs/data structures
Exports `batadv_hardif_release()`, `batadv_hardif_get_by_netdev()`, `__batadv_get_real_netdev()`, `batadv_get_real_netdev()`, `batadv_is_cfg80211_hardif()`, `batadv_is_wifi_hardif()`, `batadv_hardif_no_broadcast()`, `batadv_hardif_min_mtu()`, `batadv_update_min_mtu()`, `batadv_hardif_enable_interface()`, `batadv_hardif_disable_interface()`, and notifier `batadv_hard_if_notifier`. Core state is `struct batadv_hard_iface`, global `batadv_hardif_list`, interface status enum, `bat_priv->primary_if`, hardif neighbor list, packet type hook, and WiFi flags.

## Control flow
Notifier events create hard-interface objects for valid Ethernet non-loopback devices, activate on `NETDEV_UP`, deactivate on down events, remove on unregister/type-change, recompute MTU on MTU changes, and update primary/BLA/DAT state on address changes. Enabling links the lower netdevice to the mesh upper, calls algorithm enable hooks, installs the BATMAN ethertype packet handler, logs MTU warnings, activates if the lower device is already up, recalculates skb room, and calls the enabled hook. Disabling deactivates, removes the packet handler, selects a replacement primary if needed, calls algorithm disable hooks, purges references and outstanding packets, unlinks the upper device, updates headroom, and may stop gateway client mode.

## Dependencies
Uses BATMAN_V hardif init, BLA and DAT primary-address updates, gateway client stop, mesh-interface validation/VLAN creation, originator purge, send queue purge, TT MTU resize, Linux rtnetlink/netdevice notifier APIs, RCU, krefs, and logging.

## Integration points
This is the central bridge between Linux netdevice lifecycle and batman-adv mesh state. OGM, BLA, DAT, gateway, TT, routing algorithm hooks, and packet receive registration all depend on its state transitions and primary interface selection.

## Risks
Device lifecycle is concurrency-sensitive: RTNL assertions, RCU traversal, krefs, netdev holds, and upper-device links must be balanced. Recursive parent checks prevent batman-over-batman but depend on namespace/iflink correctness. MTU/headroom calculation influences fragmentation and generated control traffic. Broadcast suppression based on hardif neighbors can reduce traffic but risks under-forwarding if neighbor lists are stale.

## Test/build signals
Runtime logs show adding/removing/activating/deactivating interfaces and MTU warnings. Tests should cover netdevice register/unregister, up/down, MAC changes, virtual parent detection, primary replacement, gateway stop when last interface is removed, MTU with fragmentation on/off, and broadcast suppression cases with zero, one, or multiple neighbors.

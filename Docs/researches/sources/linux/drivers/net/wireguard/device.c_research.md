# Research: sources/linux/drivers/net/wireguard/device.c

## Purpose
This file binds WireGuard to Linux netdevice/rtnetlink infrastructure. It creates and destroys WireGuard interfaces, implements open/stop/transmit behavior, registers namespace and power/vmfork notifiers, and wires per-device packet queues, workqueues, sockets, peer tables, and ratelimiter state.

## Important APIs/Data Structures
- `wg_open()`, `wg_stop()`, and `wg_xmit()` implement the core `net_device_ops`.
- `wg_newlink()` allocates per-interface runtime resources and registers the netdevice.
- `wg_destruct()` performs final interface teardown after unregister.
- `wg_setup()` defines tunnel-style netdevice features, MTU/headroom/tailroom, ARPHRD type, and stats type.
- `wg_device_init()` / `wg_device_uninit()` register and unregister rtnl link ops, pernet hooks, PM notifier, and random-vmfork notifier.
- The file owns the global `device_list`, used by suspend/vmfork and namespace-exit handling.

## Control Flow
Module init calls `wg_device_init()`, which registers the `wireguard` rtnl link kind. Creating an interface invokes `wg_setup()` and `wg_newlink()`: the device gets allowed-IP state, cookie checker, peer/index hash tables, workqueues, crypt queues, handshake queue, ratelimiter, threaded NAPI, and finally `register_netdevice()`. Bringing the interface up calls `wg_open()`, which disables IPv4 redirects/address generation details, initializes UDP sockets, and flushes staged packets/keepalives for peers. Transmit calls `wg_xmit()`, validates IP protocol, resolves the peer by destination allowed IP, handles GSO segmentation, stages packets on the peer, and asks send code to encrypt/transmit. Stop and destruct paths purge queues, timers, sockets, peers, key material, and workqueues in a strict lock/refcount order.

## Dependencies
This file depends on WireGuard queueing, socket, timer, peer, ratelimiter, and message definitions. It also depends on Linux netdevice/rtnetlink, namespace, IPv4/IPv6, GSO, suspend, notifier, workqueue, RCU, and ptr-ring APIs.

## Integration Points
- Rtnetlink users create interfaces through the `link_ops.kind = KBUILD_MODNAME` registration.
- The data path integrates with `allowedips` for peer selection, `send.c` for staged packet handling, `socket.c` for UDP socket lifecycle, and `timers.c`/`noise.c` for peer session maintenance.
- Namespace exit and suspend/vmfork callbacks coordinate with all live devices via `device_list`.

## Risks
- `wg_xmit()` must preserve refcounting around peer lookup, GSO segmentation, queue insertion, and error ICMP generation; mistakes can leak SKBs or peer references.
- Teardown spans RCU, workqueues, timers, NAPI, sockets, and crypt queues, so ordering regressions can become use-after-free bugs.
- The global ratelimiter is initialized per device here; mismatched init/uninit balancing would affect other WireGuard devices.
- PM/vmfork key clearing intentionally skips autosleep configurations, so policy changes there are security-sensitive.

## Test/Build Signals
- Build coverage requires `CONFIG_WIREGUARD` with core networking, IPv4/IPv6 tunnel, workqueue, and generic netdevice support.
- DEBUG builds indirectly exercise queue/counter/ratelimiter selftests from `main.c`.
- Runtime signals include successful `ip link add type wireguard`, interface up/down, packet transmit, namespace teardown, suspend, and vmfork notifier behavior.

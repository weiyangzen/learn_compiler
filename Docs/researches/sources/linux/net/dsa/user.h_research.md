# Research: sources/linux/net/dsa/user.h

## Purpose
This header declares the DSA user netdevice interface and private per-netdev storage used by `user.c` and other DSA core files. It is the public local contract for creating, destroying, configuring, and identifying DSA user devices.

## Important APIs/Data Structures
- `struct dsa_user_priv` stores the cached tagger transmit callback, GRO cells, owning `dsa_port`, optional `netpoll`, and TC matchall entry list.
- Extern notifier blocks expose switchdev notifiers for registration by surrounding DSA initialization code.
- Function declarations cover MII bus init, user create/destroy, suspend/resume, notifier registration, host unicast install/uninstall, address sync, tagger setup, MTU change, conduit change, and VLAN filtering management.
- Inline helpers `dsa_user_to_port()` and `dsa_user_to_conduit()` convert user netdevs to DSA port and conduit netdev pointers.

## Control Flow
- This header has no runtime control flow, but the inline helpers are used throughout hot paths to recover DSA metadata from `netdev_priv()`.
- Function declarations define lifecycle phases: create/setup, runtime changes, suspend/resume, and teardown.

## Dependencies
- Includes bridge, VLAN, list, netpoll, types, DSA, and GRO cell headers.
- Depends on `struct dsa_port`, `struct dsa_switch`, `struct net_device`, and `struct netlink_ext_ack` definitions from included or forward-declared contexts.

## Integration Points
- Used by DSA taggers for `dsa_user_to_port()` and by DSA core code for lifecycle and notifier hooks.
- The cached `.xmit` callback in `dsa_user_priv` connects user netdevices to the selected CPU-port tagger.

## Risks
- `dsa_user_to_port()` assumes the netdev is a DSA user device with `struct dsa_user_priv`; callers must validate with `dsa_user_dev_check()` where device type is uncertain.
- Layout changes to `dsa_user_priv` affect hot TX paths and optional feature state such as netpoll and TC lists.

## Test/Build Signals
- Build signal is successful inclusion by taggers and user-device code under different config options.
- Runtime evidence comes from correct user-to-port and user-to-conduit conversion in TX, notifier, VLAN, MTU, and ethtool paths.

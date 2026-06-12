# Research: sources/linux/include/net/netkit.h

## Purpose
Declares the BPF-facing Netkit program/link attach, detach, query, and peer-device helper interface, with safe stubs when Netkit is disabled.

## Important APIs/Data Structures
With `CONFIG_NETKIT`, APIs include `netkit_prog_attach()`, `netkit_link_attach()`, `netkit_prog_detach()`, `netkit_prog_query()`, and an indirect-callable `netkit_peer_dev()`. Without the option, attach/detach/query return `-EINVAL` and peer lookup returns NULL.

## Control Flow
BPF syscall handling can call attach/link/detach/query helpers to manage Netkit programs. Packet or device code can call `netkit_peer_dev()` to find the paired device when the feature is built in.

## Dependencies
Depends on BPF attributes and programs, user pointers, net devices, indirect-call support, and `CONFIG_NETKIT`.

## Integration Points
Connects BPF program management to Netkit virtual devices while allowing generic code to compile when the feature is disabled.

## Risks
Disabled stubs deliberately fail with `-EINVAL`; callers must propagate or translate that error. Peer-device pointers need normal netdevice lifetime rules in enabled builds.

## Test/Build Signals
Build signals include both enabled and disabled Netkit configs. Runtime signals include BPF attach/link/query success for Netkit devices and `-EINVAL` for unsupported configurations.

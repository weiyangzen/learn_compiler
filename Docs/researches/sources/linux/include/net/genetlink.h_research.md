# Research: sources/linux/include/net/genetlink.h

## Purpose
Defines the in-kernel Generic Netlink family, operation, request info, multicast, parsing, and message construction APIs.

## Important APIs/Data Structures
`struct genl_family` describes a family, operations, multicast groups, validation policy, namespace support, locking mode, and per-socket private storage. `genl_info` carries request metadata, attributes, namespace, extack, and family context. `genl_ops`, `genl_small_ops`, and `genl_split_ops` describe command callbacks. Helpers build, parse, finalize, cancel, unicast, multicast, and reply to messages.

## Control Flow
Families register with `genl_register_family()`, receive command callbacks with `genl_info`, parse attributes through strict or deprecated helpers, build replies with `genlmsg_put*()`, and finish or cancel messages. Notifications can initialize a local `genl_info` with `genl_info_init_ntf()`. Multicast validates group indexes and maps family-local group offsets to global IDs.

## Dependencies
Depends on netlink core, network namespace support, and Generic Netlink UAPI constants.

## Integration Points
Provides the control-plane ABI infrastructure for kernel networking subsystems. It integrates with net namespaces, multicast listener authorization, netlink extack diagnostics, dump callbacks, and optional per-socket family private storage.

## Risks
Validation behavior changes by operation age and `resv_start_op`; missing policies for newer operations reject attributes. Group indexes are family-local and must be less than `n_mcgrps`. `parallel_ops` shifts serialization responsibility from core to family code.

## Test/Build Signals
Signals include family registration/unregistration, command do/dump callbacks, strict policy rejection, extack messages, multicast group listener checks, per-netns notifications, and per-socket private allocation/destruction.

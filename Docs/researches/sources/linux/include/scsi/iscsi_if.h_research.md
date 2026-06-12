# Research: sources/linux/include/scsi/iscsi_if.h

## Purpose
`iscsi_if.h` defines the netlink ABI shared by iSCSI userspace management tools and kernel transports, including event codes, request/response payloads, parameter IDs, discovery and flashnode data, statistics, CHAP records, host stats, and capability flags.

## Important APIs/Data Structures
`enum iscsi_uevent_e` defines user-to-kernel and kernel-to-user netlink event types. `struct iscsi_uevent` is the aligned main message with a type, error, transport handle, a union of down-call messages, and a union of up-call returns/events. Separate variable payload structures include `iscsi_param_info`, `iscsi_iface_param_info`, `iscsi_flashnode_param_info`, and `iscsi_path`.

Enums define target discovery type, host events, parameter categories, network params, IP/router states, interface params, connection states, common errors, session/connection params, host params, flashnode params, discovery parent type, port speed/state, ping status, CHAP type, and CHAP params. Stats structures are `iscsi_stats`, `iscsi_stats_custom`, `iscsi_chap_rec`, `iscsi_offload_host_stats`, and custom host stats. Macros convert handles to pointers and define transport capabilities and stop reasons.

## Control Flow
Userspace sends netlink events to create/bind/start/stop sessions and connections, set/get parameters, connect transport endpoints, update paths, manage CHAP/flashnode state, run pings, and request stats. Kernel transport code replies via return fields or emits kernel events for received PDUs, connection errors, session destruction, path requests, host events, login state, and ping completion.

## Dependencies
The header includes `iscsi_proto.h` for protocol constants and Linux IPv4/IPv6 address structures. It uses fixed-width integer types, packed variable-length payloads, and 64-bit alignment to maintain ABI compatibility.

## Integration Points
Open-iSCSI userspace and kernel iSCSI transport classes share this ABI. Low-level offload drivers expose capabilities, network/iface/flashnode parameters, CHAP tables, and host stats through these IDs and payloads.

## Risks
This is a userspace ABI, so enum values and structure layout are stable contracts. Comments explicitly keep `struct iscsi_uevent` size unchanged; adding fields in the wrong place can break userspace. Variable-length parameter values require careful bounds checking, and 64-bit handles must not leak invalid kernel pointer assumptions across architectures.

## Test/Build Signals
Build signals include userspace/kernel shared header compatibility and transport code compiling event dispatch tables. Runtime signals include successful session lifecycle management through netlink, parameter get/set compatibility, stats retrieval, CHAP/flashnode operations, path updates, and correct error code propagation.

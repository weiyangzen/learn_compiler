# Research: sources/linux/include/net/smc.h

## Purpose
This header declares core socket-related structures for Shared Memory Communications, including SMC-D device linkage and optional handshake-control hooks.

## Important APIs/data structures
- `SMC_MAX_PNETID_LEN` and `ISM_RESERVED_VLANID` define pnet id and reserved VLAN constants.
- `struct smc_hashinfo` holds a lock and hash-list head.
- `struct smcd_gid` stores ISM/GID identifiers.
- `struct smcd_dev` represents an SMCD/ISM device with DIBS device pointer, connection table, VLAN list, event workqueue, pnet id, link-group list, counters, waitqueue, and going-away flag.
- `struct smc_hs_ctrl` describes a named handshake controller with flags, module owner, and SYN/SYN-ACK option decision callbacks.
- `smc_call_hsbpf()` conditionally calls a per-net handshake controller under RCU when BPF handshake control is enabled.

## Control flow
SMC device users track link groups, VLANs, and events through `smcd_dev`. During TCP handshake option setup, `smc_call_hsbpf()` reads the current per-net controller and invokes the selected callback to decide whether to advertise or respond to SMC options; otherwise it returns the initial value.

## Dependencies
The header depends on device, spinlock, waitqueue, DIBS device definitions, module/list/RCU infrastructure, TCP socket and request socket forward declarations, and per-net SMC state.

## Integration points
It integrates SMC socket code with ISM/SMCD drivers, TCP handshake option paths, optional BPF handshake control, and network namespace SMC controller storage.

## Risks
The handshake macro casts `tcp_sock` to `sock` for namespace lookup, so callers must pass compatible objects. Controller callbacks run under RCU read lock and must obey RCU constraints. Device teardown must coordinate `going_away`, link-group lists, workqueues, and waiters.

## Test/build signals
Build variants include `CONFIG_SMC_HS_CTRL_BPF` enabled and disabled. Runtime signals include SMC option advertisement on SYN/SYN-ACK, BPF controller enable/disable decisions, SMCD device registration/teardown, VLAN/link-group cleanup, and namespace controller inheritance.

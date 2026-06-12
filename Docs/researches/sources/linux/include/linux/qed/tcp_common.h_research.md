# Research: sources/linux/include/linux/qed/tcp_common.h

## Purpose
This header defines TCP offload firmware parameters used by the QED stack. It describes connection setup, update, upload, and out-of-order placement metadata.

## Important APIs/data structures
`TCP_INVALID_TIMEOUT_VAL` is the sentinel timeout value. `struct ooo_opaque` carries LL2 out-of-order placement metadata. `enum tcp_connect_mode`, `enum tcp_ip_version`, and `enum tcp_seg_placement_event` classify connection mode, IP version, and segment placement. `struct tcp_init_params` initializes global TCP function timers. `struct tcp_offload_params` and `tcp_offload_params_opt2` encode MACs, VLAN, flags, IP addresses, ports, MSS, timers, windows, congestion, keepalive, retransmit, and timestamp state. `struct tcp_update_params` carries mutable connection parameters, and `struct tcp_upload_params` returns runtime TCP state.

## Control flow
Driver code initializes global TCP settings, offloads a connection with one of the offload parameter structures, optionally updates selected fields through flag bits in `tcp_update_params`, and later uploads state for teardown or migration.

## Dependencies
The header uses Linux endian integer types and firmware-compatible fixed layouts. Flag masks and shifts are local to each structure and are consumed by QED command-building code.

## Integration points
It integrates with TCP offload engine paths for active/passive connect, LL2 out-of-order receive handling, keepalive/retransmit management, and state upload back into the host network stack.

## Risks
Field layout and endian conversion are critical because these structures represent firmware commands. The two offload parameter layouts have different flag definitions and state content, so using the wrong layout for a firmware command would corrupt connection setup.

## Test/build signals
Build coverage should include TCP offload consumers. Runtime signals include successful IPv4 and IPv6 offload, active and passive connect, live parameter updates, OOO segment placement, and accurate upload state after connection teardown.

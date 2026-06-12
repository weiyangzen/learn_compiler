# Research: sources/linux/drivers/net/hyperv/rndis_filter.c

## Purpose

`rndis_filter.c` implements the RNDIS layer that sits between the netvsc netdevice driver and the lower Hyper-V NVSP channel transport. It creates and initializes the RNDIS device, sends synchronous RNDIS query/set/init/halt requests over netvsc, parses incoming RNDIS packets and responses, negotiates offloads/RSS/subchannels, and hands received data to `netvsc_recv_callback()`.

## Important APIs/Data Structures

- `struct rndis_request` wraps one outstanding RNDIS control request, its completion, response storage, inline `hv_netvsc_packet`, request message, and extended request/response buffers.
- `struct rndis_device` is allocated by `get_rndis_device()` and tracks state, request id allocation, request list, multicast work, link state, RSS key, hardware MAC, packet filter, and netdev pointer.
- Request helpers include `get_rndis_request()`, `put_rndis_request()`, `rndis_filter_send_request()`, and `rndis_filter_receive_response()`.
- Receive helpers include `rndis_filter_receive()`, `rndis_filter_receive_data()`, `rndis_get_ppi()`, and `rsc_add_data()`.
- Public entry points used by the netvsc driver include `rndis_filter_device_add()`, `rndis_filter_device_remove()`, `rndis_filter_open()`, `rndis_filter_close()`, `rndis_filter_update()`, `rndis_filter_set_device_mac()`, `rndis_filter_set_offload_params()`, `rndis_filter_set_rss_param()`, and `rndis_set_subchannel()`.

## Control Flow

- Device add allocates an RNDIS device, calls `netvsc_device_add()` to create the lower device/channel, initializes RNDIS with `RNDIS_MSG_INIT`, queries MTU, MAC address, friendly name, offload capabilities, link status, link speed, and RSS capabilities, then prepares RSS tables and optional subchannel resources.
- Control requests are allocated with a unique request id, put on `dev->req_list`, sent through `netvsc_send()`, and completed when `rndis_filter_receive_response()` matches an incoming completion by request id.
- Incoming messages enter `rndis_filter_receive()`. It validates the RNDIS header and message length, optionally dumps debug fields, then dispatches packets, query/set/init completions, and status indications.
- Packet receive validates RNDIS packet offsets and lengths, copies and scans per-packet-info blocks for VLAN, checksum, hash, and RSC identifiers, aggregates RSC fragments in `nvchan->rsc`, and calls `netvsc_recv_callback()` when a full packet is ready.
- Open and close are implemented as packet-filter changes. Open enables broadcast, all-multicast, and directed packet types; close cancels pending multicast work and clears the filter.
- Offload setup queries host NDIS offload capabilities, derives Linux feature flags and transmit checksum masks, and sends selected offload parameters back to the host.
- RSS setup sends an NDIS receive-scale parameter object, including the driver indirection table and Toeplitz key, and `rndis_set_subchannel()` asks NVSP to allocate subchannels before programming RSS.
- Device remove sends an optional halt, marks the netvsc device destroying, waits for send/receive completion drain, removes the lower netvsc device, and frees the RX table.

## Dependencies

- `hyperv_net.h` supplies RNDIS/NVSP structures, netvsc device structures, constants, and lower transport functions.
- `netvsc_trace.h` provides tracepoints for RNDIS and NVSP send/receive events.
- Kernel facilities used include completions, spinlocks, workqueues, wait queues, SKBs, netdevice features, VLAN/checksum definitions, NLS/UCS2 conversion, RTNL assertions, and VMBus packet send APIs.

## Integration Points

- `netvsc_drv.c` calls this file to create/remove devices, open/close RNDIS data mode, update multicast filters, set MAC addresses, set RSS, set offloads, and allocate subchannels.
- Lower netvsc/NVSP code calls `rndis_filter_receive()` for inbound RNDIS messages.
- `netvsc_linkstatus_callback()` in the netdevice driver handles RNDIS status indications dispatched from this file.
- The host-facing protocol is RNDIS control messaging over NVSP/VMBus; Linux-facing behavior is expressed as netdev features, RSS tables, link state, and receive SKBs.

## Risks

- RNDIS parsing is offset-heavy. The code validates many offsets and lengths before copying from host-provided buffers; any missed validation would be a memory safety risk.
- Request completion depends on matching request ids under `request_lock`; lost completions or stale requests can hang callers waiting on completions.
- RSC aggregation state is per channel. Out-of-order or malformed fragment markers can force drops, and stale `nvchan->rsc` state would corrupt the next packet.
- Offload negotiation varies by NVSP protocol version. Using the wrong NDIS object size or enabling unsupported checksum/RSC features can produce host-side failures.
- Remove/halt ordering must prevent new sends while waiting for outstanding completions. The `destroy` flag and memory barriers are part of that contract.

## Test/Build Signals

- Build signal: all RNDIS/NVSP constants, NDIS offload structures, and tracepoints resolve when the Hyper-V network driver is compiled.
- Initialization signal: `rndis_filter_device_add()` should obtain MAC, MTU, link status, offload caps, and RSS caps, then return a usable `struct netvsc_device`.
- Control-path signal: RNDIS query/set/init completions should match requests without timeout or "no rndis request found" errors.
- Receive signal: VLAN, checksum, hash, and RSC packet paths should produce valid SKBs through `netvsc_recv_callback()` and reject malformed offsets or lengths.
- Teardown signal: `rndis_filter_device_remove()` should halt, drain outstanding channel work, remove the lower device, and leave `rx_table` cleared.

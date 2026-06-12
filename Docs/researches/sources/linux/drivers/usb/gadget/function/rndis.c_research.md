# Research: sources/linux/drivers/usb/gadget/function/rndis.c

## Purpose
`rndis.c` implements the Remote NDIS control-message parser and response engine used by USB Ethernet gadget functions. It manages RNDIS state, answers host OID queries/sets, wraps and unwraps Ethernet packets with RNDIS packet headers, and signals response availability to the owning function.

## Important APIs/data structures
The central external object is `struct rndis_params`, defined in `rndis.h`, which stores state, net device pointers, filter state, link parameters, vendor metadata, response callback, and response queue lock. Internally, `oid_supported_list` defines advertised OID support, `rndis_add_response()` allocates queued responses, and `rndis_ida` assigns configuration numbers. Public APIs include `rndis_register()`, `rndis_deregister()`, `rndis_msg_parser()`, `rndis_set_param_*()`, `rndis_add_hdr()`, `rndis_rm_hdr()`, response queue getters/freeing, link signaling, and uninitialization.

## Control flow
An owning function registers with `rndis_register()` and configures device, vendor, medium, speed, and host MAC metadata. EP0 control data is passed to `rndis_msg_parser()`, which dispatches INIT, HALT, QUERY, SET, RESET, and KEEPALIVE messages. Query responses are built by `gen_ndis_query_resp()` from device stats, MAC addresses, media state, and constants; set responses are handled by `gen_ndis_set_resp()`, with packet-filter changes moving the state between initialized and data-initialized and controlling carrier/queue state. Responses are queued and signaled through `params->resp_avail()`, then drained through `rndis_get_next_response()` and `rndis_free_response()`.

## Dependencies
The implementation depends on Linux network device APIs, `sk_buff`, rtnl stats, IDA allocation, optional procfs debug support, endian/unaligned access helpers, `u_rndis.h`, and the RNDIS/NDIS structures in `rndis.h` and `ndis.h`.

## Integration points
RNDIS function drivers use this file for control-plane behavior while `u_ether`/`gether` carry the Ethernet data path. `rndis_add_hdr()` is used before transmitting an Ethernet frame to the host, and `rndis_rm_hdr()` parses host-to-device RNDIS packet messages into an skb queue. Link connect/disconnect events are exposed as RNDIS indicate-status messages.

## Risks
RNDIS is host-sensitive and the code includes compatibility behavior for unspecified Windows OIDs/messages. Response buffers are limited by the eventual USB buffer copy path; adding larger OID responses needs care. `rndis_rm_hdr()` performs minimal validation beyond message type and pull/trim operations, so malformed packet headers are a fuzzing surface. State transitions depend on `params->filter` and `params->dev` being configured before host messages arrive.

## Test/build signals
Build coverage should include RNDIS gadget support and optional debug procfs variants. Runtime signals are Windows or RNDIS host enumeration, successful INIT/QUERY/SET/KEEPALIVE exchanges, carrier toggling when packet filters change, response queue drain without leaks, and bidirectional Ethernet traffic with correct RNDIS header add/remove behavior.

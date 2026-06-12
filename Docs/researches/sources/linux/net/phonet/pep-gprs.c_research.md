# Research: sources/linux/net/phonet/pep-gprs.c

## Purpose

`pep-gprs.c` adapts a Phonet pipe endpoint socket into a point-to-point network device for carrying IPv4/IPv6 packets over GPRS-style Phonet pipe data.

## Important APIs and Data Structures

`struct gprs_dev` stores the backing Phonet socket, original socket callbacks, and allocated `net_device`. Public functions are `gprs_attach()` and `gprs_detach()`. Netdevice operations are `gprs_open()`, `gprs_close()`, and `gprs_xmit()`. Socket callback replacements are `gprs_state_change()`, `gprs_data_ready()`, and `gprs_write_space()`.

## Control Flow

`gprs_attach()` allocates a `gprs%d` netdevice, registers it, then under the socket lock installs `gprs_dev` as `sk_user_data` and replaces socket callbacks. Receive readiness drains `pep_read()` packets, identifies IPv4 or IPv6 from the first nibble, fixes alignment if the pipe data header leaves the payload misaligned, and injects packets with `netif_rx()`. Transmit accepts only IPv4/IPv6 skbs, attaches socket ownership, sends through `pep_write()`, updates device stats, and stops/wakes the queue based on pipe credits. `gprs_detach()` restores callbacks, unregisters the netdevice, and drops the held socket reference.

## Dependencies

The file depends on pipe helpers from `pep.c`, Phonet GPRS headers, netdevice registration, skb fragment-list handling, TCP state constants used by Phonet pipe sockets, and network stack RX/TX entry points.

## Integration Points

`pep.c` exposes `PNPIPE_ENCAP` socket option handling that calls `gprs_attach()` and `gprs_detach()`. The resulting netdevice bridges normal IP networking to Phonet pipe endpoint flow control.

## Risks

Callback replacement is sensitive: `sk_user_data` must be unique, original callbacks must be restored exactly, and detach must not race with socket close or data-ready callbacks. Fragment-list wrapping avoids payload copies but risks malformed skb accounting if lengths/truesize are mishandled. Queue wake/stop behavior depends on pipe credits, so missed `write_space` callbacks can stall TX.

## Test and Build Signals

Validation should toggle `PNPIPE_ENCAP_IP`, confirm `gprs%d` device registration/removal, transmit IPv4 and IPv6 skbs through `pep_write()`, receive pipe data into IP packets, test close/disconnect carrier behavior, and run under lockdep for socket callback transitions.

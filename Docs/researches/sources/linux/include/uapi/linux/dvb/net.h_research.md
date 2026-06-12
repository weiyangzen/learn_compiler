# Research: sources/linux/include/uapi/linux/dvb/net.h

## Purpose
This header defines the DVB network interface API for creating and managing IP-over-MPEG-TS network interfaces.

## Important APIs/data structures
`struct dvb_net_if` specifies a transport stream PID, interface number, and feed type. Feed types are `DVB_NET_FEEDTYPE_MPE` for Multi Protocol Encapsulation and `DVB_NET_FEEDTYPE_ULE` for Ultra Lightweight Encapsulation. Ioctls include `NET_ADD_IF`, `NET_REMOVE_IF`, and `NET_GET_IF`.

The header also preserves a binary compatibility structure `struct __dvb_net_if_old` and old ioctl encodings for callers that do not pass `feedtype`.

## Control flow
Userspace fills a PID and feed type, calls `NET_ADD_IF`, and receives or uses an interface number. It can query an interface with `NET_GET_IF` and remove it with `NET_REMOVE_IF`.

## Dependencies
The header includes `linux/types.h` and relies on ioctl macros from the including environment. It is normally paired with a tuned frontend and demux input stream.

## Integration points
It integrates MPEG-TS data services with the Linux network stack by creating DVB-backed net devices. It depends on frontend tuning and demux routing to deliver the PID that carries encapsulated IP packets.

## Risks
The old and new ioctl numbers intentionally overlap but use different structure sizes, so compatibility handling matters. Wrong PID or feed type selection creates an interface that exists but cannot receive useful traffic.

## Test/build signals
Build tests should compile both current and old structures. Runtime tests can add an MPE and ULE interface on a known adapter, query it, inspect the created netdev, and remove it cleanly.

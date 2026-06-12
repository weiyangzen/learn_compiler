# Research: sources/linux/include/uapi/linux/wireless.h

## Purpose
Defines the legacy Linux Wireless Extensions ioctl/event ABI for configuring and inspecting wireless interfaces.

## Important APIs/data structures
Exports `WIRELESS_EXT`, many `SIOCSIW*`/`SIOCGIW*` ioctl numbers, event IDs, private ioctl type encodings, size limits, mode/quality/encoding/power/retry/scan/auth constants, request structs such as `iw_param`, `iw_point`, `iw_freq`, `iw_quality`, `iw_scan_req`, `iw_encode_ext`, `iw_statistics`, `union iwreq_data`, `struct iwreq`, `struct iw_range`, `iw_priv_args`, and `iw_event`.

## Control flow
User space issues wireless ioctls with `struct iwreq`, drivers return scalar or pointer-based data, and wireless events are emitted in packed event streams for link, scan, auth, and custom notifications.

## Dependencies
Includes Linux types, socket, if headers, and `stddef.h` or kernel `stddef` for offsets.

## Integration points
Used by legacy wireless tools, compatibility paths in drivers, `/proc/net/wireless`, and event consumers. Modern stacks often prefer cfg80211/nl80211, but this ABI remains exposed.

## Risks
The ABI has 32/64-bit packing concerns, pointer-bearing `iw_point` data, large historical compatibility surface, and many fixed numeric ioctl values that cannot change.

## Test/build signals
Signals include wireless-tools compatibility, ioctl get/set operations, scan result parsing, WPA auth parameter handling, event stream parsing, and 32-bit compat tests.

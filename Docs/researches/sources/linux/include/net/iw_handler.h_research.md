# Research: sources/linux/include/net/iw_handler.h

## Purpose
This header defines the in-kernel Wireless Extensions handler API. It lets wireless drivers expose arrays of standard and private ioctl handlers while common WEXT core code validates ioctl metadata, copies user payloads, emits events, and handles 32-bit compat stream layout.

## Important APIs and Data Structures
`struct iw_request_info` carries command and request flags such as `IW_REQUEST_FLAG_COMPAT`. `iw_handler` is the generic driver callback type taking `net_device`, request info, `union iwreq_data`, and optional extra payload. `struct iw_handler_def` points to standard/private handler arrays, private argument descriptions, and optional wireless stats callback. `struct iw_ioctl_description` describes payload type, flags, token size, and min/max token counts for standard ioctls. `struct iw_spy_data` stores spy addresses, quality samples, thresholds, and threshold state.

Helper APIs include `wireless_send_event()`, `wireless_nlevent_flush()`, compat-aware event length helpers, `iwe_stream_add_event()`, `iwe_stream_add_point()`, `iwe_stream_add_value()`, and checked wrappers that return `ERR_PTR(-E2BIG)` when stream space is exhausted.

## Control Flow
WEXT core receives an ioctl, consults ioctl descriptions to validate payload size and copy data, constructs `iw_request_info`, and calls the matching handler from the driver's `iw_handler_def`. A handler can return `EIWCOMMIT` to request a later commit operation. Drivers or WEXT helpers can build event streams and send events to userspace through netlink/event paths.

## Dependencies
The header depends on `linux/wireless.h` UAPI structures, Ethernet address definitions, netdevice declarations, optional private ioctl support (`CONFIG_WEXT_PRIV`), WEXT core (`CONFIG_WEXT_CORE`), and compat-mode event sizes (`CONFIG_COMPAT`).

## Integration Points
Legacy wireless drivers attach `iw_handler_def` to `net_device`. `net/core/wireless.c` implements the wrapper and event stream helpers. Userspace tools using Wireless Extensions interact through the ioctl ABI, while driver modules use this header for the internal callback contract.

## Risks
The API is legacy and ioctl/compat sensitive. Handler arrays are index-based, so a wrong slot maps an ioctl to the wrong operation. Event stream construction must respect `ends` limits and compat layout to avoid truncation or kernel data leaks. Private ioctl metadata must match handler expectations or WEXT core will copy the wrong amount of data.

## Test and Build Signals
Signals include WEXT-enabled driver builds, standard and private ioctl operations, 32-bit userspace on 64-bit kernel compat tests, wireless event delivery, spy/threshold event behavior, and checked stream helpers returning `-E2BIG` instead of overflowing event buffers.

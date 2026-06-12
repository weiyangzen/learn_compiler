# Research: sources/linux/include/net/bluetooth/rfcomm.h

## Purpose

This header defines the kernel-facing RFCOMM protocol interface for the Linux Bluetooth stack. It covers RFCOMM frame constants, multiplexer control commands, DLC/session state, socket-private data, TTY ioctls, and helper APIs used by RFCOMM core, socket, and optional TTY support.

## Important APIs/data structures

- Frame and control constants include `RFCOMM_SABM`, `RFCOMM_DISC`, `RFCOMM_UA`, `RFCOMM_DM`, `RFCOMM_UIH`, MCC commands such as `RFCOMM_MSC`, `RFCOMM_RPN`, `RFCOMM_PN`, default MTU/credits, timeout values, and V.24 modem signal bits.
- `struct rfcomm_hdr`, `struct rfcomm_cmd`, and `struct rfcomm_mcc` model packed RFCOMM frame/control headers.
- `struct rfcomm_pn`, `struct rfcomm_rpn`, `struct rfcomm_rls`, and `struct rfcomm_msc` encode parameter negotiation, remote port negotiation, line status, and modem status control payloads.
- `struct rfcomm_session` owns an L2CAP-backed `socket`, session timer, state/flags, initiator role, default DLC parameters, and a DLC list.
- `struct rfcomm_dlc` represents a data link connection with queues, timer, mutex, state/flags, refcount, DLCI/address, security/role fields, credit flow control counters, owner pointer, and callbacks for data, state, and modem status.
- `struct sockaddr_rc`, `struct rfcomm_conninfo`, and `struct rfcomm_pinfo` define the socket address, connection info option, and socket-private RFCOMM state.
- `struct rfcomm_dev_req`, `struct rfcomm_dev_info`, and `struct rfcomm_dev_list_req` define user-visible RFCOMM TTY device ioctl payloads.

## Control flow

The RFCOMM core allocates a DLC with `rfcomm_dlc_alloc()`, opens it with source/destination Bluetooth addresses and a channel via `rfcomm_dlc_open()`, sends data with `rfcomm_dlc_send()`, and closes it with `rfcomm_dlc_close()`. Incoming connections flow through `rfcomm_connect_ind()` and may be accepted with `rfcomm_dlc_accept()`. Flow control is mediated by credit counters and throttling helpers: `rfcomm_dlc_throttle()` sets `RFCOMM_RX_THROTTLED` and calls `__rfcomm_dlc_throttle()`, while `rfcomm_dlc_unthrottle()` clears the bit and calls `__rfcomm_dlc_unthrottle()`. Reference lifetime is controlled by `rfcomm_dlc_hold()` and `rfcomm_dlc_put()`.

## Dependencies

The file includes `<linux/refcount.h>` and relies on Bluetooth and kernel networking types such as `bdaddr_t`, `struct socket`, `struct sock`, `struct sk_buff`, `struct sk_buff_head`, `struct timer_list`, `struct mutex`, `struct list_head`, `gfp_t`, `u8`, `u16`, `u32`, `sa_family_t`, `__user`, and ioctl macros. Optional TTY setup depends on `CONFIG_BT_RFCOMM_TTY`.

## Integration points

RFCOMM sockets use `sockaddr_rc`, `rfcomm_pinfo`, `rfcomm_init_sockets()`, and `rfcomm_cleanup_sockets()`. DLC and session code use the exported DLC/session functions and callbacks. TTY integration uses the `RFCOMMCREATEDEV`, `RFCOMMRELEASEDEV`, `RFCOMMGETDEVLIST`, `RFCOMMGETDEVINFO`, and `RFCOMMSTEALDLC` ioctl definitions plus `rfcomm_dev_ioctl()`. Security and link policy settings are exposed through `RFCOMM_LM_*` flags.

## Risks

The DLC object mixes locking, timers, queues, refcounting, callbacks, and owner state, so lifetime and callback ordering are high-risk areas. Throttle helpers rely on atomic bit transitions to avoid duplicate throttle/unthrottle calls. Userspace-visible ioctl structures and flag bits must not be repurposed accidentally, as shown by the reserved `RFCOMM_DEFUNCT_BIT4` comment. Packed frame layouts and one- or two-byte length handling must match RFCOMM framing exactly.

## Test/build signals

Builds should exercise both `CONFIG_BT_RFCOMM_TTY=y` and disabled configurations to cover real and stub TTY initialization paths. Runtime tests should cover DLC open/close, refcount release, credit exhaustion/replenishment, modem status changes, socket address handling, deferred setup, and ioctl list/query operations. Protocol tests should verify PN/RPN/MSC encoding and throttling transitions.

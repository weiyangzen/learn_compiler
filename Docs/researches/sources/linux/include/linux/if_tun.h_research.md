# Research: sources/linux/include/linux/if_tun.h

## Purpose
This header provides kernel helpers and message tagging definitions for the universal TUN/TAP driver, including socket/ring access and XDP-frame pointer tagging.

## Important APIs/Data Structures
`TUN_XDP_FLAG` marks a pointer as an XDP frame. `TUN_MSG_UBUF`, `TUN_MSG_PTR`, and `struct tun_msg_ctl` classify queued message control payloads. When TUN is built, `tun_get_socket()`, `tun_get_tx_ring()`, `tun_is_xdp_frame()`, `tun_xdp_to_ptr()`, `tun_ptr_to_xdp()`, and `tun_ptr_free()` are available. Disabled builds provide error-pointer or no-op stubs.

## Control Flow
The XDP helpers encode a frame pointer by setting the low flag bit and decode by masking it out. Socket/ring accessors expose file-backed TUN state to other code. Disabled configurations return `-EINVAL` error pointers or safe neutral results.

## Dependencies
It imports TUN and virtio-net UAPI definitions and relies on `struct file`, `struct socket`, `struct ptr_ring`, and `struct xdp_frame` visibility from users.

## Integration Points
TUN/TAP driver code, virtio networking, XDP paths, and file-backed virtual network integrations use these helpers.

## Risks
Pointer tagging assumes the low bit is free due to pointer alignment. Callers must not pass tagged pointers to APIs expecting ordinary pointers. Disabled stubs require error handling.

## Test/Build Signals
Signals include TUN built-in/module/disabled builds, XDP transmit tests, pointer-freeing tests, virtio-net header behavior, and file descriptor socket/ring access tests.

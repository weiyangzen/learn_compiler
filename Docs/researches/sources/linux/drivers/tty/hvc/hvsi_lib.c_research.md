# Research: sources/linux/drivers/tty/hvc/hvsi_lib.c

## Purpose
This file provides a reusable HVSI packet protocol helper for HVC backends. It handles packet framing, version handshake, modem-control queries/updates, data packet extraction, connection close, and open/close sequencing around a `struct hvsi_priv`.

## Important APIs/data structures
Public helpers are `hvsilib_get_chars()`, `hvsilib_put_chars()`, `hvsilib_read_mctrl()`, `hvsilib_write_mctrl()`, `hvsilib_establish()`, `hvsilib_open()`, `hvsilib_close()`, and `hvsilib_init()`. The code operates on `struct hvsi_priv`, using its callbacks, input buffer state, sequence number, modem control state, `opened`, `established`, and `is_console` flags.

## Control flow
`hvsilib_init()` stores backend get/put callbacks. Establishment sends or responds to version packets, waits for protocol open, reads modem control, sets DTR, and marks the connection open. Reads first consume buffered data packets, then fetch and classify complete HVSI packets. Writes wrap payloads in `VS_DATA_PACKET_HEADER` packets. Close clears opened state for non-console terminals, optionally drops DTR, and sends close.

## Dependencies
It depends on `asm/hvsi.h`, Linux delay/slab/console types, tty modem-control constants, and the HVC header for port references.

## Integration points
`hvc_vio.c` and `hvc_opal.c` use this library for their HVSI protocol modes. It delegates actual byte transport to backend-specific hypervisor or OPAL get/put callbacks.

## Risks
The protocol assumes packet sends usually succeed and returns partial errors only from the transport callback. Input resynchronization drops invalid buffers. `opened` guards against races where the HVC core may call `get_chars` during notifier setup. Console connections are intentionally not torn down the same way as normal tty connections.

## Test/build signals
Runtime signals include successful HVSI version handshake, modem-control query completion, DTR changes, data packet transfer, `-EPIPE` on lost establishment, and correct behavior when used by both VIO and OPAL backends.

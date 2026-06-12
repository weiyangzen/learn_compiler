# Research: sources/linux/include/soc/tegra/ivc.h

## Purpose

This header defines the Tegra Inter-VM Communication channel abstraction used for shared-memory frame queues between Linux and a peer processor or execution environment, including BPMP transport.

## Important APIs/data structures

- `struct tegra_ivc`: channel state containing peer device, RX/TX `iosys_map` regions, current queue positions, physical addresses, notification callback, frame count, and frame size.
- Queue APIs: `tegra_ivc_read_get_next_frame()`, `tegra_ivc_read_advance()`, `tegra_ivc_write_get_next_frame()`, and `tegra_ivc_write_advance()`.
- State APIs: `tegra_ivc_notified()` and `tegra_ivc_reset()`.
- Sizing/init APIs: `tegra_ivc_align()`, `tegra_ivc_total_queue_size()`, `tegra_ivc_init()`, and `tegra_ivc_cleanup()`.

## Control flow

A user initializes an IVC channel with mapped RX/TX queues, physical addresses, frame count, frame size, and a notify callback. After reservation, `tegra_ivc_reset()` resets shared queue state and the peer is notified. On notification from the peer, `tegra_ivc_notified()` advances internal reset/ready state. Receive flow peeks the next frame with `read_get_next_frame()`, consumes data from the returned map, then calls `read_advance()`. Transmit flow obtains a writable frame with `write_get_next_frame()`, fills it, and publishes it with `write_advance()`.

## Dependencies

The header depends on Linux device, DMA address, `iosys_map`, and type definitions. It forward-declares the internal IVC frame header and leaves implementation details to the IVC source file.

## Integration points

BPMP channels in `bpmp.h` can carry a `struct tegra_ivc *`. Other Tegra remote-processor or firmware interfaces can use the same frame-queue abstraction for mailbox-like shared memory transport. The notify callback connects IVC queue state changes to the platform-specific doorbell or mailbox mechanism.

## Risks

IVC is a lock-step shared-memory protocol; consumers must respect frame alignment, queue sizing, reset ordering, and read/write advance semantics. Accessing a frame after advancing it can race with the peer. `tegra_ivc_notified()` can return `-EAGAIN` while reset is in progress, so clients must not treat every notification as data-ready. Incorrect physical addresses or cache/DMA attributes can corrupt communication.

## Test/build signals

Build signals include users of `iosys_map` and DMA mapping APIs. Runtime signals include successful channel reset handshakes, no unexpected `-EAGAIN` after initialization settles, stable frame transfer under full/empty queue conditions, and working peer notifications for BPMP or other Tegra firmware clients.

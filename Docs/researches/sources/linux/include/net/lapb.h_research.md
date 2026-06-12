# Research: sources/linux/include/net/lapb.h

## Purpose
This header defines internal LAPB protocol state, frame constants, timers, and subsystem entry points. LAPB provides the link-layer state machine used by X.25-style networking.

## Important APIs and Data Structures
Constants define LAPB frame types (`I`, `S`, `U`), supervisory commands (`RR`, `RNR`, `REJ`), unnumbered commands (`SABM`, `SABME`, `DISC`, `DM`, `UA`, `FRMR`), poll/final bits, FRMR reasons, command/response markers, addresses, default mode/window/timers, and modulus sizes. The state enum covers disconnected, awaiting connection, awaiting disconnection, data transfer, and frame reject states.

`struct lapb_frame` stores parsed control fields including type, sequence numbers, command/response, poll/final, and original control bytes. `struct lapb_cb` is the per-connection control block with device pointer, mode/state, sequence variables, condition flags, retry/timer values, timers, queues, window, callback table, FRMR data, lock, and refcount. Declared functions cover interface callbacks, input processing, output scheduling, state-machine helpers, frame decode/control send, and timer operations.

## Control Flow
Incoming data is decoded by `lapb_data_input()` and `lapb_decode()`, updates state/sequence variables, and may notify upper layers through connect/disconnect/data indication callbacks. Outbound data is queued, `lapb_kick()` transmits frames within the send window, acknowledgements remove frames through `lapb_frames_acked()`, and timer expiry triggers enquiry or timeout responses. Control helpers establish or disconnect the data link and send FRMR on protocol errors.

## Dependencies
The header depends on LAPB UAPI definitions, refcounts, netdevices, sk_buffs, timers, spinlocks, and callback definitions from `linux/lapb.h`.

## Integration Points
LAPB implementation files (`lapb_iface.c`, `lapb_in.c`, `lapb_out.c`, `lapb_subr.c`, `lapb_timer.c`) share this header. Upper-layer protocol users integrate through the registered callback table for connection and data events.

## Risks
Sequence-number validation depends on the configured modulus and window; wrong mode/window combinations can break acknowledgement handling. Timer flags and timer objects must stay synchronized to avoid duplicate timeout work. Control-frame parsing errors should produce FRMR state without corrupting queues. The debug macro is compile-time gated by `LAPB_DEBUG`.

## Test and Build Signals
Signals include LAPB link setup/teardown, standard and extended mode sequence handling, retransmission after T1 expiry, delayed acknowledgement via T2, reject/RNR handling, FRMR generation on invalid frames, queue cleanup on disconnect, and refcount-safe teardown.

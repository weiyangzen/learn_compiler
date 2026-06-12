# Research: sources/linux/drivers/accessibility/speakup/spk_ttyio.c

## Purpose
- Implements Speakup's tty/line-discipline transport backend for external serial-style synthesizers, providing open/close, write, receive, flow-control, and immediate-output helpers through the `spk_io_ops` interface.
- It is the reusable userspace-kernel transport layer used by most non-ISA Speakup synth modules in this subset.

## Important APIs/Data Structures
- Important interfaces are `spk_ttyio_ops`, `spk_ttyio_register_ldisc()`, `spk_ttyio_unregister_ldisc()`, `spk_ttyio_synth_probe()`, `spk_ttyio_release()`, and `spk_ttyio_synth_immediate()`.
- Core data structures are `struct spk_ldisc_data`, which stores a one-byte receive buffer or a synth receive callback plus a completion, and the `spk_ttyio_ldisc_ops` line-discipline descriptor registered as `N_SPEAKUP`.

## Control Flow
- Probe resolves a tty device name or serial index, opens the tty exclusively, forces hardware flow control if possible, temporarily tags the tty so `spk_ttyio_ldisc_open()` accepts only Speakup-owned opens, sets the `N_SPEAKUP` line discipline, and stores the resulting tty in `synth->dev`.
- At runtime writes go through `tty->ops->write()`, Unicode output is UTF-8 encoded manually, receive callbacks either feed bytes to `read_buff_add()` or place them in the one-byte completion-backed buffer for synchronous reads, and release closes the tty and line discipline cleanly.

## Dependencies
- Depends on tty core internals, line-discipline registration, flow-control termios state, and the shared Speakup `spk_synth`/`spk_io_ops` abstractions.
- It also assumes synth modules will either provide `read_buff_add()` for streaming inbound data or rely on the synchronous `synth_in()` and `synth_in_nowait()` helpers backed by the single-byte receive buffer.

## Integration Points
- This file is the common transport for synth modules such as `acntsa`, `apollo`, `audptr`, `bns`, `decext`, `dectlk`, `dummy`, `ltlk`, `spkout`, and `txprt`.
- It isolates tty and line-discipline complexity from those drivers, letting them focus on synth command vocabularies and, when needed, custom catch-up logic.

## Risks
- The line-discipline handshake is delicate: it uses a global `speakup_tty` marker and a mutex to ensure only Speakup can successfully attach `N_SPEAKUP`, so changes here can easily introduce cross-tty races or unintended line-discipline reuse.
- The synchronous receive path only buffers one byte at a time, making it correct for simple command/response synths but fragile if callers ever assume larger burst buffering without a `read_buff_add()` callback.

## Test/Build Signals
- Runtime success is that the `N_SPEAKUP` line discipline registers, external synths probe cleanly over tty devices, and immediate/buffered output plus receive callbacks behave without I/O errors.
- Build confidence comes from matching current tty APIs, especially line-discipline hooks, exclusive open helpers, and termios manipulation.

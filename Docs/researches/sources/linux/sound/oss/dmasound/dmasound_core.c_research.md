# Research: sources/linux/sound/oss/dmasound/dmasound_core.c

## Purpose

`dmasound_core.c` is the machine-independent OSS layer for the legacy DMA sound stack used by Atari, Amiga, and Q40 style backends. It registers `/dev/dsp`, `/dev/audio`, `/dev/mixer`, and `/dev/sndstat` style interfaces, owns the write queue, translates OSS ioctls into shared sound settings, and delegates hardware operations through `dmasound.mach`.

## Important APIs and Data Structures

- Exported module-facing state and entry points: `dmasound`, `dmasound_write_sq`, `dmasound_init()`, `dmasound_deinit()`, and `dmasound_catchRadius`.
- Queue state lives in `struct sound_queue dmasound_write_sq`; this file manages buffer allocation, queue indices, fragment sizing, blocking state, sync state, and wait queues.
- The low-level hardware contract is the `dmasound.mach` operation table from `dmasound.h`, used for DMA allocation/free, interrupt setup/cleanup, format setup, mixer hooks, `play()`, `silence()`, queue setup, and status reporting.
- File operations are grouped as `sq_fops` for DSP/audio writes and ioctls, `mixer_fops` for mixer ioctls, and `state_fops` for `/dev/sndstat`.
- Translation dispatch is through `TRANS` callbacks selected by `sound_copy_translate()` based on `dmasound.soft.format`.

## Control Flow

Backend drivers fill `dmasound.mach` and call `dmasound_init()`. Initialization registers the DSP, status, and mixer devices, initializes queue defaults, calls the backend interrupt initializer, and prints the combined core/backend revision.

On `open()`, the core takes a module reference on the backend, allocates the default write buffers, initializes default hard/soft settings if no one owns shared resources, and rejects read mode because this subset only implements output. On the first `write()`, poll space query, or block size query, `sq_setup()` locks the queue parameters, calls `dmasound.mach.init()`, calculates fragment sizes in internal hardware bytes versus user-visible bytes, and calls the backend `write_sq_setup()` hook if present.

`sq_write()` appends data to an incomplete rear fragment when possible, otherwise waits for queue space unless nonblocking, uses `sound_copy_translate()` to fill DMA buffers, updates rear/count only after the copy succeeds, and calls `dmasound.mach.play()` to kick hardware. Backend interrupt handlers are expected to consume `write_sq`, decrement active/count state, and wake `action_queue` or `sync_queue`.

Ioctls handle OSS reset/sync/post, format/rate/channel negotiation, fragment sizing, buffer space reporting, capability reporting, and fall through to mixer ioctls for mixer commands. `SNDCTL_DSP_SYNC` drains with `sq_fsync()`, then resets output queue state.

## Dependencies

This file depends on Linux module, sound core, OSS soundcard ioctls, poll/waitqueue primitives, mutexes, spinlocks, user-copy helpers, and the local `dmasound.h` definitions. It relies on backend code for all real hardware actions and for DMA-safe memory allocation. Optional 8-bit law conversion tables are compiled under `HAS_8BIT_TABLES`.

## Integration Points

The Amiga Paula and Q40 files in this group are direct users: they assign `dmasound.mach`, set default settings, provide `TRANS` implementations, and call `dmasound_init()`/`dmasound_deinit()`. The core also integrates with the legacy sound device registration API via `register_sound_dsp()`, `register_sound_mixer()`, and `register_sound_special()`.

## Risks

Queue locking is partly historical and relies on OSS sequencing rules; parameter changes after the queue is locked return errors or can produce surprising effects. Shared resource ownership is simple bitmask state and comments note multi-threaded users can violate assumptions. Fragment size conversion depends on sample sizes and stereo flags being coherent. `/dev/sndstat` uses fixed-size formatting and trusts low-level `state_info()` not to exceed its allocation. `dmasound_setup()` references `catchRadius`, so it depends on macros or aliases from the included header.

## Test/Build Signals

Build signals include successful compilation with each backend that provides a complete `MACHINE` table and, when enabled, successful export of law conversion tables. Runtime signals include device registration success, backend IRQ initialization success, correct `SNDCTL_DSP_GETBLKSIZE`/`GETOSPACE` after format changes, blocking and nonblocking writes waking on interrupts, `SNDCTL_DSP_SYNC` draining or timing out cleanly, and `/dev/sndstat` staying below `STAT_BUFF_LEN`.

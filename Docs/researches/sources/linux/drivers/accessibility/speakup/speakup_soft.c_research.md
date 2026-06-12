# Research: sources/linux/drivers/accessibility/speakup/speakup_soft.c

## Purpose
- Implements the software-synth backend that exposes Speakup output to userspace through `/dev/softsynth` and `/dev/softsynthu` instead of directly driving speech hardware.
- It turns the core speech buffer into a character or UTF-8 stream, lets userspace feed back spoken indices, and maps a subset of Speakup runtime settings into an initialization string for the userspace synthesizer.

## Important APIs/Data Structures
- Important interfaces are `softsynth_probe()`, `softsynth_release()`, `softsynth_open()/close()`, `softsynth_read()`, `softsynthu_read()`, `softsynth_write()`, `softsynth_poll()`, `softsynth_is_alive()`, `softsynth_adjust()`, and `get_index()`.
- Important data structures are the `synth_soft` descriptor, the two `miscdevice` instances, the `vars[]` table including `PAUSE`, `VOICE`, and `FREQUENCY`, and the `last_index`/`init_pos` state used to coordinate reads and index callbacks.

## Control Flow
- Probe registers the two misc devices once, after which userspace opens one of them to mark the synth alive. Read calls block on `speakup_event` until Speakup has buffered output or a flush request, prepend a synthesized initialization string derived from current vars, then drain buffered characters as either Latin-1-ish bytes or UTF-8 depending on which device is read.
- Userspace writes an integer index back through `softsynth_write()`, `get_index()` hands that number to the core, and `softsynth_adjust()` mirrors the core `PUNC_LEVEL` into the synth's own `PUNCT` variable so punctuation policies stay aligned.

## Dependencies
- Depends on miscdevice infrastructure, poll/waitqueue primitives, the core speech buffer and `speakup_event` wakeup path, and the shared var/sysfs helpers.
- It also assumes a userspace process is willing to open and drain `/dev/softsynth` or `/dev/softsynthu`; otherwise the backend reports itself dead and Speakup speech cannot progress.

## Integration Points
- This file is the integration bridge between the in-kernel Speakup review engine and userspace synthesizer daemons, replacing all hardware transport concerns with character-device semantics.
- It also participates in core indexing and punctuation policy feedback, making it more tightly coupled to high-level Speakup behavior than a typical thin hardware driver.

## Risks
- The backend is only as reliable as its userspace reader: if nothing opens the devices or the reader stops draining them, Speakup output backs up and the synth appears dead.
- Its read path mixes initialization text, flush markers, and buffered speech under lock/unlock transitions, so changes here can easily affect event wakeups, tty restart timing, or UTF-8 correctness.

## Test/Build Signals
- The clearest runtime signals are successful creation of `/dev/softsynth` and `/dev/softsynthu`, readable data streams from those devices, and working index round-trips from userspace back into Speakup.
- Build confidence comes from successful miscdevice registration and clean interaction with the core event/buffer APIs, since those are the critical contracts for this backend.

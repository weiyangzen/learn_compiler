# Research: sources/linux/sound/sparc/dbri.c

## Purpose
Implements the ALSA platform driver for Sun DBRI audio hardware paired with a CS4215 multimedia codec. It programs DBRI command queues, pipes, time slots, descriptors, and CHI codec framing to provide playback, capture, mixer controls, proc diagnostics, and OF platform binding.

## Important APIs/data structures
- `struct snd_dbri` is the card-private state with mapped DBRI registers, coherent command/interrupt/descriptor DMA block, pipe table, command lock, CS4215 state, and playback/capture stream info.
- `struct dbri_dma` is the coherent hardware-visible block containing `cmd[]`, `intr[]`, and `desc[]`.
- `struct dbri_pipe` tracks SDP state, descriptor ownership, time-slot length, pipe links, and fixed-receive pointers.
- `struct dbri_streaminfo` maps one ALSA playback or capture stream to a DBRI pipe, DMA buffer, offset, size, and mixer gains.
- `struct cs4215` stores data/control time-slot bytes, status/version, precision, channel count, and codec position on the CHI frame.
- `snd_dbri_ops` implements ALSA PCM callbacks; `dbri_controls[]` implements CS4215 mixer controls.

## Control flow
- `module_platform_driver(dbri_sbus_driver)` binds OF nodes named `SUNW,DBRIe` and `SUNW,DBRIf`.
- `dbri_probe()` allocates an ALSA card, maps registers, allocates coherent DMA command memory, requests IRQ, initializes DBRI, initializes CS4215, creates PCM/mixer/proc entries, and registers the card.
- Low-level command flow allocates command slots with `dbri_cmdlock()`, writes command words, and submits them through `dbri_cmdsend()`/`dbri_cmdwait()`.
- PCM `hw_params` configures CS4215 rate/format/channels and maps the ALSA DMA buffer; `prepare` builds descriptors for the whole buffer; `trigger` submits or resets pipes.
- Interrupt handling reads DBRI status, handles SBus errors, processes the interrupt ring, dispatches transmit/receive completion, advances stream offsets, and notifies ALSA periods.

## Dependencies
- ALSA core, PCM, PCM params, mixer controls, info/proc, and initval.
- SPARC OF platform devices, SBus register access, coherent DMA mapping, and shared IRQs.
- CS4215 codec programming is local to this file; DBRI register, command, descriptor, and pipe constants are also local.

## Integration points
- Firmware binding uses `dbri_match[]`.
- ALSA PCM uses `snd_pcm_set_managed_buffer_all()` with continuous DMA memory.
- Mixer controls manipulate `dbri->mm.data[]`, `dbri->mm.ctrl[]`, and stream gains, then call `cs4215_setdata()` to push time-slot data.
- Proc entries expose register state and, when debug is compiled in, pipe state.

## Risks
- Descriptor ownership and `next_desc[]` ring handling are concurrency-sensitive and coupled to interrupt completion.
- DMA unmapping uses runtime buffer sizing; mismatches between mapped byte count and unmap byte count would be risky on strict DMA platforms.
- CHI/CS4215 setup is tightly ordered; bad pipe or time-slot changes can make the codec disappear or produce silent audio.
- The debug path is compile-time gated by `DBRI_DEBUG`, so some diagnostics are unavailable in normal builds.

## Test/build signals
- Build depends on the SPARC platform driver environment and ALSA PCM/control/info support.
- Probe success should log DBRI plus CS4215 version and create one full-duplex PCM.
- Playback/capture tests should validate period interrupts, `snd_dbri_pointer()` monotonicity modulo buffer size, and clean trigger stop/reset.
- Mixer tests should exercise playback/capture volume, output switches, monitor volume, mic boost, and HPF updates.

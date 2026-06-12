# Research: sources/linux/sound/pci/trident/trident_main.c

## Purpose

This file contains the main hardware implementation for the ALSA Trident 4DWave DX/NX and SiS SI7018 driver. It handles AC97 bus access, voice register programming, channel allocation, PCM/foldback/S/PDIF operation, mixer controls, gameport support, chip initialization, proc diagnostics, interrupt handling, voice cleanup, and suspend/resume.

## Important APIs/data structures

- Local AC97 operations `snd_trident_codec_read()` and `snd_trident_codec_write()` implement DX, NX, and SI7018-specific codec transactions.
- Exported voice APIs `snd_trident_alloc_voice()`, `snd_trident_free_voice()`, `snd_trident_start_voice()`, `snd_trident_stop_voice()`, and `snd_trident_write_voice_regs()` provide the central hardware voice interface.
- PCM helpers include `snd_trident_hw_params()`, `snd_trident_playback_prepare()`, capture prepare variants, foldback prepare, S/PDIF prepare, and the shared `snd_trident_trigger()`.
- Hardware descriptors define playback, capture, foldback, generic S/PDIF, and SI7018 S/PDIF capabilities.
- PCM registration APIs `snd_trident_pcm()`, `snd_trident_foldback_pcm()`, and `snd_trident_spdif_pcm()` create ALSA PCM devices and attach operation tables.
- Mixer controls cover global music/wave volume, per-PCM front volume/pan/reverb/chorus, rear path, IEC958 switch/default/mask/stream status, and active/inactive per-substream control notification.
- `snd_trident_tlb_alloc()` creates the NX TLB table, silent page, and ALSA utility memory header used by `trident_memory.c`.

## Control flow

`snd_trident_create()` enables PCI, sets a 30-bit DMA mask, initializes locks and channel limits, requests PCI regions and IRQ, allocates NX TLB support when needed, initializes default IEC958 bits, runs the variant-specific chip init, creates AC97/mixer controls, initializes all 64 voice records and 32 PCM mixer records, enables ESO/MIDLP interrupts, and creates the proc entry.

Variant initialization is split into `snd_trident_4d_dx_init()`, `snd_trident_4d_nx_init()`, and `snd_trident_sis_init()`. DX and NX reset PCI legacy configuration and AC97, wait for codec readiness, disable or configure legacy IRQ behavior, stop all voices, and for NX enable or disable TLB virtual addressing. SI7018 delegates reset to `snd_trident_sis_reset()`, enables bank B, stops voices, and initializes S/PDIF status.

PCM open allocates a hardware PCM voice, stores it in runtime private data, and applies buffer constraints. Playback/foldback/S/PDIF paths optionally allocate an extra PCM voice to generate period interrupts when the period is not exactly half the buffer. Prepare routines translate ALSA runtime state into voice fields, DMA addresses or TLB offsets, deltas, ESO/CSO values, format control bits, volume/pan fields, and SI7018 attributes, then write hardware channel registers. Capture on non-SI7018 also programs legacy DMA registers and the SB capture control register.

`snd_trident_trigger()` handles ALSA sync groups, computes voice and interrupt-enable masks, records the sample timer for spurious IRQ filtering, toggles S/PDIF control registers, starts/stops bank B voices, updates `T4D_AINTEN_B`, and starts/stops legacy capture DMA when needed.

`snd_trident_interrupt()` filters shared IRQs for address and MPU401 sources. For channel interrupts, it reads the sample timer and bank interrupt bits, acknowledges bank A, walks bank B voices, drops interrupts for unused voices, filters spurious interrupts by timer delta, performs isync/isync2 correction for capture/S/PDIF/extra voices, temporarily releases `reg_lock` around `snd_pcm_period_elapsed()`, acknowledges bank B, and forwards MPU401 interrupts when present.

Suspend marks the device in suspend, changes power state, and suspends AC97 codecs. Resume reruns the variant init, resumes codecs, restores music/wave volume, reenables ESO interrupts, returns to D0, and clears the suspend flag.

## Dependencies

This file depends on `trident.h` for all device structures and register definitions, Linux PCI/I/O/IRQ/DMA/gameport/PM APIs, ALSA core, PCM, AC97, control, TLV, proc info, IEC958 constants, MPU-401, and ALSA utility memory. NX playback TLB allocation depends on `snd_trident_alloc_pages()` and `snd_trident_free_pages()` from `trident_memory.c`.

## Integration points

- `trident.c` calls `snd_trident_create()` and the PCM/gameport creation functions declared in `trident.h`.
- `trident_memory.c` services TLB-backed PCM buffer mapping for NX devices through the voice `memblk` field.
- ALSA PCM runtime integration is through operation tables for playback, capture, SI7018 capture, foldback, NX foldback, S/PDIF, and SI7018 S/PDIF.
- ALSA control integration is through AC97 mixer creation plus Trident-specific mixer and IEC958 controls.
- MIDI integration forwards `MPU401_IRQ` to the rawmidi helper created by `trident.c`.
- Optional gameport integration is compiled under `IS_REACHABLE(CONFIG_GAMEPORT)`.

## Risks

- Hardware behavior is highly variant-specific; many paths branch on DX, NX, or SI7018 and program different register layouts.
- Extra interrupt-generator voices and isync correction are complex and sensitive to period geometry, sample timer thresholds, and start ordering.
- The interrupt handler manually unlocks and relocks `reg_lock` around ALSA callbacks; future edits must preserve lock state and interrupt acknowledgement ordering.
- `snd_trident_spdif_open()` appears to select the SI7018 and non-SI7018 hardware descriptors in a counterintuitive way, so S/PDIF capability changes require careful validation.
- Non-SI7018 capture uses legacy DMA registers and assumes contiguous DMA addressing even when playback may use NX TLB scatter-gather buffers.
- Mixer control activation is tied to PCM substream numbers and the fixed 32-control arrays.
- PM resume reinitializes hardware but only restores selected registers, relying on ALSA and AC97 layers for the rest.

## Test/build signals

- Build coverage should include `CONFIG_SND_TRIDENT`, `CONFIG_PM_SLEEP`, and gameport reachable/unreachable configurations.
- Probe-time signals include successful PCI enablement, DMA mask setup, region and IRQ request, optional NX TLB allocation, variant init, AC97 mixer creation, Trident controls, proc entry, and ESO interrupt enablement.
- Functional tests should cover DX/NX/SI7018 playback, capture, foldback where present, S/PDIF where present, MIDI IRQ forwarding on DX/NX, per-PCM mixer controls becoming active/inactive, NX scatter-gather playback, and suspend/resume.
- Failure signals include AC97 codec ready errors, TLB allocation failure, IRQ request failure, no period interrupts, high spurious IRQ counts in proc output, S/PDIF control mismatch, and voice allocation exhaustion.

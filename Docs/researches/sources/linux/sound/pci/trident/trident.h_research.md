# Research: sources/linux/sound/pci/trident/trident.h

## Purpose

This header is the shared contract for the Trident 4DWave DX/NX and SiS SI7018 ALSA driver. It defines device IDs, register maps, AC97 and serial-interface bit fields, voice and TLB data structures, PCM mixer state, the top-level `struct snd_trident`, and cross-file function prototypes.

## Important APIs/data structures

- `TRIDENT_DEVICE_ID_DX`, `TRIDENT_DEVICE_ID_NX`, and `TRIDENT_DEVICE_ID_SI7018` encode PCI vendor/device pairs used by probe and runtime variant checks.
- `TRID_REG()` converts a register offset into an I/O port address using `struct snd_trident::port`.
- Global, interrupt, channel, AC97, S/PDIF, gameport, and SI7018 serial-interface register constants name the hardware programming surface.
- `struct snd_trident_tlb` describes the NX virtual-memory table, backing DMA buffer, memory block header, and silent page.
- `struct snd_trident_voice` models a hardware voice, including allocation type, channel register fields, TLB memory block, PCM substream, extra interrupt-generator voice, S/PDIF/capture/foldback flags, spurious IRQ tracking, and optional private cleanup.
- `struct snd_4dwave` stores synth voice arrays and wavetable allocation accounting.
- `struct snd_trident_pcm_mixer` stores per-PCM voice volume, pan, reverb volume, and chorus volume.
- `struct snd_trident` is the top-level device object containing PCI/card resources, AC97 codecs, PCM devices, raw MIDI, TLB state, channel maps, locks, S/PDIF state, mixer controls, and optional gameport.
- Prototypes publish chip creation, PCM creation, voice management, voice register programming, PM ops, and TLB allocation/free helpers across the three module objects.

## Control flow

This header has no executable control flow. It structures control flow in the other files: `trident.c` allocates `struct snd_trident` and dispatches feature creation based on `device`; `trident_main.c` uses register definitions and voice fields to initialize hardware, program PCM/foldback/S/PDIF, service interrupts, and manage PM; `trident_memory.c` uses `snd_trident_tlb` and `snd_trident_memblk_arg` for NX page-table allocation.

## Dependencies

The header includes ALSA PCM, MPU-401, AC97 codec, and utility memory headers. It also expects PCI ID constants from Linux PCI headers in including translation units. The TLB and memory block definitions depend on ALSA `snd_util_mem` internals used by `trident_memory.c`.

## Integration points

- `trident.c`, `trident_main.c`, and `trident_memory.c` all include this header.
- ALSA core integration flows through the exported prototypes for card creation, PCM creation, voice allocation, and PM ops.
- The voice structure is shared by PCM runtime callbacks, interrupt handling, mixer controls, and synth-facing exported helpers.
- NX TLB support is coordinated through `struct snd_trident::tlb` and the `snd_trident_alloc_pages()` / `snd_trident_free_pages()` prototypes.

## Risks

- Many register fields are plain integers with variant-specific layouts; incorrect `device` checks can program DX fields as NX/SI7018 fields or vice versa.
- `struct snd_trident_voice` combines PCM, synth, interrupt timing, and private extension fields, so initialization and cleanup must clear all relevant flags to avoid stale behavior.
- Channel allocation state is split between `ChanMap`, `ChanPCMcnt`, `synth.ChanSynthCount`, and per-voice flags.
- TLB constants assume 4096-byte Trident pages and a maximum 4096-page address space; allocator code must adapt carefully to host `PAGE_SIZE`.
- Public prototypes exported for synth or other module use increase the cost of changing voice semantics.

## Test/build signals

- Build success requires every register, structure, and prototype user in `trident.c`, `trident_main.c`, and `trident_memory.c` to compile without mismatches.
- Runtime signals include correct variant identification, AC97 readiness, PCM voice allocation, S/PDIF control exposure, NX TLB operation, and PM callbacks resolving when `CONFIG_PM_SLEEP` is enabled.
- ABI-sensitive signals include external users resolving exported voice helpers and not observing changed structure assumptions within this module build.

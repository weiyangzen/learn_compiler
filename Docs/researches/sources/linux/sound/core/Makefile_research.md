# Research: sources/linux/sound/core/Makefile

## Purpose
`sound/core/Makefile` maps core ALSA Kconfig symbols to built-in or module objects and defines composite object membership for the ALSA core, PCM, DMAengine PCM, control LED, raw MIDI, UMP, timer, hwdep, sequencer-device, hrtimer, and compressed offload components.

## Important APIs/Data Structures
- `snd-y` defines the base ALSA core object set: sound, init, memory, control, misc, and device code.
- Optional base additions include procfs info, OSS info, ISA DMA, OSS sound core, vmaster, jack, and control-jack support.
- `snd-pcm-y` defines PCM core contents and conditionally adds timer, ELD, and IEC958 support.
- Per-object include flags add `-I$(src)` for PCM trace/control trace users.
- Composite objects include `snd-pcm-dmaengine`, `snd-ctl-led`, `snd-rawmidi`, `snd-ump`, `snd-timer`, `snd-hrtimer`, `snd-hwdep`, `snd-seq-device`, and `snd-compress`.
- Directory recursion is controlled for `oss/` and `seq/`.

## Control Flow
Kbuild expands each `obj-$(CONFIG_*)` entry according to configuration. Composite `*-y` and `*-$(CONFIG_*)` variables determine which source files are linked into each ALSA module or built-in object.

## Dependencies
- Symbols from `sound/core/Kconfig` and other ALSA configuration files.
- Source files listed in this directory and subdirectories.
- Trace header inclusion requirements for `pcm_lib.o`, `pcm_native.o`, and `control.o`.

## Integration Points
- `CONFIG_SND` builds the central `snd` object containing `control.c`.
- `CONFIG_SND_PCM` builds `snd-pcm`, used by nearly all PCM drivers.
- `CONFIG_SND_COMPRESS_OFFLOAD` builds `snd-compress` from `compress_offload.c`.
- `CONFIG_SND_OSSEMUL` and `CONFIG_SND_SEQUENCER` recurse into additional core subdirectories.

## Risks
- Composite object membership affects exported symbol availability and module lifetimes.
- Optional procfs/OSS/debug-related objects alter userspace-visible interfaces.
- Missing `-I$(src)` on trace users would break local trace header inclusion.

## Test/Build Signals
- Config builds should cover `CONFIG_SND=y/m`, `CONFIG_SND_PCM`, `CONFIG_SND_COMPRESS_OFFLOAD`, `CONFIG_SND_UMP_LEGACY_RAWMIDI`, OSS emulation, and sequencer.
- Inspect built module contents to confirm optional objects are linked only under their config symbols.
- Tracepoint builds should compile `control.o` with local include access.

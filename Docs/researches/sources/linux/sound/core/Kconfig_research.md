# Research: sources/linux/sound/core/Kconfig

## Purpose
`sound/core/Kconfig` declares the core ALSA feature symbols used by drivers and higher-level ALSA subsystems, including PCM, timers, raw MIDI, UMP, compressed offload, jack support, OSS emulation, procfs/debug options, control API hardening, and helper libraries.

## Important APIs/Data Structures
- Core tristates include `SND_TIMER`, `SND_PCM`, `SND_DMAENGINE_PCM`, `SND_HWDEP`, `SND_SEQ_DEVICE`, `SND_RAWMIDI`, `SND_UMP`, `SND_COMPRESS_OFFLOAD`, and `SND_HRTIMER`.
- Feature booleans include `SND_PCM_TIMER`, `SND_PROC_FS`, `SND_VERBOSE_PROCFS`, `SND_CTL_FAST_LOOKUP`, `SND_CTL_INPUT_VALIDATION`, `SND_CTL_DEBUG`, `SND_JACK`, `SND_JACK_INPUT_DEV`, and OSS compatibility controls.
- Test/debug symbols include `SND_CORE_TEST`, `SND_DEBUG`, `SND_DEBUG_VERBOSE`, `SND_PCM_XRUN_DEBUG`, and `SND_JACK_INJECTION_DEBUG`.
- `SND_MAX_CARDS` configures card count when dynamic minors are enabled.
- The file sources `sound/core/seq/Kconfig` for sequencer options.

## Control Flow
Kconfig evaluates symbol dependencies and selects before Kbuild consumes them. For example, `SND_PCM` selects `SND_TIMER` when PCM timers are enabled, `SND_RAWMIDI` selects sequencer device support when the sequencer is enabled, and `SND_UMP` selects raw MIDI. Debug and procfs options gate additional code paths in core source files.

## Dependencies
- Kernel facilities such as KUnit, input, procfs, debugfs, high-resolution timers, XArray multi-index support, old OSS core, and x86 DMA scatter-gather buffer support.
- `sound/core/Makefile` maps these symbols to object files.

## Integration Points
- ALSA drivers select these symbols to obtain core APIs.
- `SND_CTL_FAST_LOOKUP`, `SND_CTL_INPUT_VALIDATION`, and `SND_CTL_DEBUG` directly change behavior in `control.c`.
- `SND_COMPRESS_ACCEL` enables task-oriented accelerator paths in `compress_offload.c`.

## Risks
- Optional validation/debug symbols can expose driver bugs that are hidden in lean builds.
- OSS emulation and procfs options affect userspace-visible ABI files.
- Disabling `SND_PCM_TIMER` can break userspace setups that rely on PCM timer behavior.

## Test/Build Signals
- Build matrices should cover minimal ALSA, full debug/procfs, OSS emulation, compressed offload, UMP, and KUnit configurations.
- `SND_CORE_TEST` should run KUnit tests when selected.
- Control API tests should compare behavior with and without fast lookup and input validation.

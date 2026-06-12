# Research: sources/linux/sound/pci/ac97/ac97_local.h

## Purpose

`ac97_local.h` declares internal AC97 helper functions shared across files in `sound/pci/ac97`. It exposes codec naming and register update helpers from `ac97_codec.c`, and conditionally exposes procfs setup/teardown hooks from `ac97_proc.c`.

## Important APIs and Data Structures

- `snd_ac97_get_name()` resolves a raw codec ID to a vendor/model string and can apply codec patches when an AC97 instance is provided.
- `snd_ac97_update_bits_nolock()` updates masked register bits when the caller already holds the AC97 register mutex.
- Procfs hooks under `CONFIG_SND_PROC_FS`: `snd_ac97_bus_proc_init()`, `snd_ac97_bus_proc_done()`, `snd_ac97_proc_init()`, and `snd_ac97_proc_done()`.
- Without procfs support, the proc hooks are macros that compile to empty `do { } while (0)` blocks.

## Control Flow

The header itself has no runtime flow. It controls compilation paths: procfs-enabled builds call real helpers, while procfs-disabled builds compile the same call sites into no-ops. The nolock update declaration supports call paths that already hold `reg_mutex` and need to avoid recursive locking.

## Dependencies

The declarations depend on AC97 core types such as `struct snd_ac97` and `struct snd_ac97_bus` being available to including files. The procfs section depends on `CONFIG_SND_PROC_FS`.

## Integration Points

`ac97_codec.c` uses these declarations internally and provides the named functions. Other AC97 implementation files such as PCM/proc helpers can include this header to share private functionality without exporting it as a public ALSA API.

## Risks

Using `snd_ac97_update_bits_nolock()` without holding the register mutex can race register cache and hardware writes. Procfs no-op macros mean call sites must not depend on side effects when procfs is disabled. Because this is a private header, adding declarations here can create tight coupling among AC97 implementation files.

## Test/Build Signals

Build signals include successful AC97 builds with `CONFIG_SND_PROC_FS=y` and `n`, no unresolved proc symbols in no-proc builds, and no duplicate declarations with public ALSA headers. Runtime signals include proc entries appearing only in procfs-enabled builds and register updates staying coherent under mutex-protected callers.

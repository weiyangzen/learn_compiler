# Research: sources/linux/sound/core/info.c

## Purpose
This file implements ALSA's `/proc/asound` information interface. It provides creation, registration, file operations, card subdirectories, text/binary proc entries, and helper parsers used by ALSA drivers and OSS emulation.

## Important APIs/Data Structures
`struct snd_info_entry` is the registered proc entry object. `struct snd_info_private_data` holds per-open buffers and private file state. Public APIs include `snd_info_init()`, `snd_info_done()`, `snd_info_create_module_entry()`, `snd_info_create_card_entry()`, `snd_info_register()`, `snd_info_free_entry()`, `snd_card_rw_proc_new()`, `snd_info_get_line()`, and `snd_info_get_str()`.

## Control Flow
Global init creates `/proc/asound`, optional `oss` and `seq` subdirectories, then registers version, minor, card, and OSS info entries. Entry creation links children under their parent but actual proc dentries are created later by `snd_info_register()`, recursively. Text entries use seq_file and optional buffered writeback on release; binary/data entries use custom proc operations and caller-supplied callbacks. Card creation makes `/proc/asound/cardN` and an `id` entry, while card registration adds a symlink using the card id.

## Dependencies
It depends on procfs, seq_file, ALSA card init/free paths, module reference counting, and optional minor/card/OSS init functions.

## Integration Points
`init.c` calls card proc create/register/disconnect/free helpers. `mixer_oss.c`, `hwdep.c`, and many drivers create card or module entries through this API.

## Risks
Proc entry lifetime is subtle: `entry->p` is cleared separately from freeing the `snd_info_entry`. Text write buffers are capped at 16 KiB and only delivered on close. Module references must be acquired on open and released on close. Reserved names must stay aligned with card-id generation to avoid proc collisions.

## Test/Build Signals
Build requires `CONFIG_SND_PROC_FS` for most users. Runtime checks include `/proc/asound/version`, `cards`, `modules`, card symlinks, recursive removal on hot-unplug, and read/write behavior for `oss_mixer` or driver proc files.

# Research: sources/linux/include/sound/info.h

## Purpose
This header defines ALSA's procfs information interface. It provides text/data proc entries, callback operations, card/module entry creation, card proc lifecycle helpers, and OSS information registration hooks.

## Important APIs/Data Structures
`struct snd_info_buffer` tracks proc text buffer state. `struct snd_info_entry_text` stores text read/write callbacks. `struct snd_info_entry_ops` stores file-style operations for data entries. `struct snd_info_entry` represents a proc node with name, mode, content type, callback union, parent, module, private data/free hook, proc entry pointer, mutex, and child/list links. APIs include `snd_info_init`, `snd_info_done`, line/string helpers, entry creation/free/register, card proc create/register/free/disconnect/id-change, `snd_card_proc_new`, `snd_card_rw_proc_new`, `snd_card_ro_proc_new`, and OSS info registration when enabled.

## Control Flow
ALSA core initializes the info layer, cards create proc roots and per-card entries, drivers attach read/write callbacks, and entries are registered with procfs during card registration. With `CONFIG_SND_PROC_FS` disabled, inline stubs keep drivers buildable while most creation calls return neutral or error values.

## Dependencies
The header includes Linux poll and seq_file support plus `sound/core.h`. OSS proc integration is gated by `CONFIG_SND_OSSEMUL` and `CONFIG_SND_PROC_FS`.

## Integration Points
PCM, rawmidi, OSS, HDA, and card drivers use this interface for diagnostic proc entries. `snd_iprintf` maps ALSA info output onto `seq_printf` when procfs support is enabled.

## Risks
Proc callbacks must synchronize against device teardown and avoid exposing stale private data. Disabled-procfs stubs mean callers should not assume entries exist. Text buffer helper behavior differs from normal file IO and must respect buffer limits.

## Test/Build Signals
Build signals include `CONFIG_SND_PROC_FS` enabled and disabled. Runtime signals include visible `/proc/asound` entries, correct read/write output, clean card removal without dangling proc nodes, and OSS info entries when emulation is enabled.

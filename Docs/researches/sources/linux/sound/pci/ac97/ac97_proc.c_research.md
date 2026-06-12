# Research: sources/linux/sound/pci/ac97/ac97_proc.c

## Purpose

`ac97_proc.c` implements the ALSA procfs diagnostics for AC'97 and MC'97 codecs. It creates per-codec proc entries that summarize capabilities, current setup, extended audio/modem state, SPDIF state, jack/function information, and raw register dumps.

## Important APIs/Data Structures

- `snd_ac97_proc_read_main()` formats the main per-codec report.
- `snd_ac97_proc_read_functions()` prints AC'97 2.3 function information from page 1.
- `snd_ac97_proc_read()` handles normal codecs and AD1881-family multi-codec selection.
- `snd_ac97_proc_regs_read_main()` dumps even registers from `0x00` through `0x7e`.
- Under `CONFIG_SND_DEBUG`, `snd_ac97_proc_regs_write()` allows direct register writes through the `+regs` proc entry.
- Public lifecycle functions:
  - `snd_ac97_proc_init()`
  - `snd_ac97_proc_done()`
  - `snd_ac97_bus_proc_init()`
  - `snd_ac97_bus_proc_done()`
- Static text tables decode stereo enhancement names, SPDIF slot/rate names, double-rate slot names, function names, and jack locations.

## Control Flow

Bus setup calls `snd_ac97_bus_proc_init()` to create a `codec97#<num>` directory under the card proc root. Each codec then calls `snd_ac97_proc_init()` to create a readable summary entry and a readable raw register entry.

When the summary entry is read, `snd_ac97_proc_read()` locks `ac97->page_mutex`. For AD1881-compatible chained codecs it iterates through detected subcodecs, selects each one through `AC97_AD_SERIAL_CFG`, prints each summary, then reselects all codecs. Other codecs go straight to `snd_ac97_proc_read_main()`.

`snd_ac97_proc_read_main()` prints cached identity/capability fields, reads live registers for current setup, decodes extended audio and modem bits, optionally switches to AC'97 page 1 for revision/function information, then restores the prior page.

The raw register read path follows the same AD1881 subcodec selection logic before dumping registers.

## Dependencies

- Uses ALSA info/proc APIs such as `snd_info_create_card_entry()`, `snd_info_set_text_ops()`, `snd_info_free_entry()`, `snd_iprintf()`, and `snd_info_get_line()`.
- Depends on `sound/ac97_codec.h`, `sound/asoundef.h`, `ac97_local.h`, and `ac97_id.h` for codec structs, register constants, ID tests, and helper formatting macros.
- Calls AC'97 I/O helpers including `snd_ac97_read()`, `snd_ac97_write()`, `snd_ac97_write_cache()`, and `snd_ac97_update_bits()`.
- Requires `ac97->page_mutex` when paging or selecting AD18xx subcodecs.

## Integration Points

- Called by AC'97 bus and codec creation/destruction code.
- Diagnostic output reflects state written by `ac97_patch.c`, `ac97_pcm.c`, and generic mixer code because it reads both cached fields and live registers.
- The debug write path integrates with developer workflows when `CONFIG_SND_DEBUG` is enabled, allowing manual register pokes.
- AD18xx reporting integrates with the chained-codec state populated by Analog Devices patch logic.

## Risks

- Proc reads perform live register access. Code must preserve AC'97 page and AD18xx codec selection, or subsequent mixer operations may address the wrong register bank or subcodec.
- The debug write path can corrupt codec state if used with invalid values, although it restricts writes to even registers below `0x80` and 16-bit values.
- Output mixes cached capability fields and live hardware reads; discrepancies can occur if register cache and hardware diverge.
- AD18xx special handling depends on `ac97->spec.ad18xx.id[]` being correctly populated.

## Test/Build Signals

- Build signal is successful compilation of AC'97 proc support with and without `CONFIG_SND_DEBUG`.
- Runtime signal is creation of `codec97#<bus>`, `ac97#<addr>-<num>` or `mc97#<addr>-<num>`, and `+regs` entries.
- Diagnostic signal is readable output with valid capability, rate, SPDIF, and modem fields for representative codecs.
- AD18xx signal is multiple subcodec sections plus an "AD18XX configuration" block without leaving codec selection altered.

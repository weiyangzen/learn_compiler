# Research: sources/linux/sound/pci/lola/lola_proc.c

## Purpose

`lola_proc.c` provides debug procfs diagnostics for the Lola driver when `CONFIG_SND_DEBUG` is enabled. It dumps codec topology, allows direct codec read/write experiments, and prints selected BAR and DSD register state.

## Important APIs and Data Structures

- `lola_proc_debug_new` registers `codec`, `codec_rw`, and `regs` proc entries with ALSA.
- `lola_proc_codec_read` walks the same NID layout parsed at probe and prints vendor, function, stream, pin, clock, and mixer widget details.
- `lola_proc_codec_rw_write/read` store and expose the last direct codec command result in `chip->debug_res` and `debug_res_ex`.
- `lola_proc_regs_read` dumps BAR0, BAR1, and all 32 DSD register blocks.

## Control Flow

After the core probe finishes creating PCM and mixer objects, `lola_proc_debug_new` registers debug entries. Reads issue codec parameter reads or direct MMIO reads on demand. Writes to `codec_rw` parse four integers per line as NID, verb, data, and extdata, then issue a codec read and store the result for the next read.

## Dependencies

The file depends on ALSA info/proc helpers, MMIO read helpers, `lola_codec_read`, `lola_read_param`, and topology fields from `struct lola`. It is built only through the Makefile's `CONFIG_SND_DEBUG` conditional.

## Integration Points

This is a diagnostic integration layer, not required for normal PCM or mixer operation. It shares the same codec command path as the core driver and can therefore exercise CORB/RIRB while the device is live.

## Risks

Direct codec access can perturb device state if arbitrary set-like verbs are issued through `codec_rw`. The register dump reads fixed ranges and all DSD slots, so it assumes BAR mappings remain valid and the card is initialized. Because reads use live codec commands, failing hardware can make proc reads slow or error-prone.

## Test and Build Signals

With `CONFIG_SND_DEBUG=y`, the module should build with `lola_proc.o` and expose `codec`, `codec_rw`, and `regs` under the ALSA card proc directory. Reading `codec` should mirror parsed topology; reading `regs` should show BAR and DSD values without RIRB timeout warnings.

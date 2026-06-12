# Research: sources/linux/sound/pci/emu10k1/emuproc.c

## Purpose
`emuproc.c` creates ALSA procfs diagnostics for EMU10K1-family devices. It reports card type, FX routing, S/PDIF status, capture rates, voice allocator state, FX8010 register dumps, disassembled FX8010 microcode, and optional debug register accessors.

## Important APIs and Data Structures
- Public initializer: `snd_emu10k1_proc_init()`.
- Proc read callbacks include `snd_emu10k1_proc_read()`, `snd_emu10k1_proc_spdif_read()`, `snd_emu10k1_proc_rates_read()`, `snd_emu10k1_proc_acode_read()`, and `snd_emu10k1_proc_voices_read()`.
- Binary FX8010 proc data is served by `snd_emu10k1_fx8010_read()` through `snd_emu10k1_proc_ops_fx8010`.
- `struct emu10k1_reg_entry` maps FX8010 register ranges to symbolic names for SB Live and Audigy disassembly.
- Under `CONFIG_SND_DEBUG`, read/write helpers expose raw I/O registers, PTR register banks, and EMU1010 FPGA route/register state.

## Control Flow
`snd_emu10k1_proc_init()` registers always-on proc entries for the general EMU report, voice state, FX8010 GPR/TRAM/code binary views, and decoded FX8010 microcode. It conditionally registers S/PDIF and capture-rate entries based on card capabilities, and debug-only register poking entries when `CONFIG_SND_DEBUG` is enabled.

The main report walks all hardware voices and prints send routing/amounts from PTR registers. It handles Audigy and SB Live layouts separately because send-route registers and available FX busses differ. For non-E-MU cards it also prints output/input channel names and the currently selected multichannel capture sources.

S/PDIF diagnostics split by card family. E-MU models acquire the EMU1010 FPGA lock and read HANA lock/rate/status registers. Other models decode CD-ROM and optical/coax S/PDIF channel-status registers through `snd_emu10k1_proc_spdif_status()`.

FX8010 binary reads choose a base register from the proc entry name, allocate a temporary buffer, read the requested 32-bit register range, and copy the byte slice to user space. The decoded microcode view reads paired low/high instruction words, selects the SB Live or Audigy disassembler, and prints symbolic operands with raw hex words.

## Dependencies
This file depends on ALSA info/proc helpers, `snd_iprintf()`, `snd_card_ro_proc_new()`, `snd_card_proc_new()`, and `snd_card_rw_proc_new()`. Hardware access goes through `snd_emu10k1_ptr_read()`, `snd_emu10k1_ptr20_read()`, `snd_emu10k1_efx_read()`, and EMU1010 FPGA helpers. It uses register and routing definitions from `<sound/emu10k1.h>` plus P16V register names from `p16v.h`.

## Integration Points
The card initialization path calls `snd_emu10k1_proc_init()` after the core `struct snd_emu10k1` is initialized. The output reflects state owned by PCM, mixer, FX8010, voice, and EMU1010 routing code. Debug write entries are direct hardware integration points and can mutate I/O or pointer registers.

## Risks
Proc output is diagnostic but reads live hardware state; values can race with stream triggers and IRQ updates. Debug register writers are intentionally powerful and can put hardware into invalid states. The FX8010 binary reader trusts proc entry names to choose register spaces and allocates `count + 8`, so callers with large reads depend on ALSA proc bounds. EMU1010 FPGA reads can cause GPIO interrupt side effects, as noted by the source comments.

## Test and Build Signals
Build coverage depends on `CONFIG_SND_PROC_FS`; raw register accessors additionally depend on `CONFIG_SND_DEBUG`. Runtime signals are the presence of entries such as `emu10k1`, `voices`, `fx8010_gpr`, `fx8010_code`, `fx8010_acode`, optional `spdif-in`, and optional `capture-rates`. Useful checks are reading these files while idle and during playback/capture, confirming no kernel warnings, sane voice-use text, and valid FX8010 dump sizes for Audigy versus non-Audigy cards.

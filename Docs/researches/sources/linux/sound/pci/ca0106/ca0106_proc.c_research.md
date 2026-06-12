# Research: sources/linux/sound/pci/ca0106/ca0106_proc.c

## Purpose

`ca0106_proc.c` provides optional ALSA procfs diagnostics and register access helpers for the CA0106 driver. It reports IEC958/SPDIF input lock/status details, dumps direct and indexed registers in multiple widths/ranges, and provides controlled proc write paths for direct registers, indexed registers, and I2C ADC writes.

## Important APIs/Data Structures

- `struct snd_ca0106_category_str` maps IEC958 consumer category values to printable names.
- `snd_ca0106_con_category` contains the category table used by IEC958 status decoding.
- `snd_ca0106_proc_dump_iec958()` decodes consumer and professional IEC958 status fields into human-readable text.
- Read callbacks include `snd_ca0106_proc_iec958()`, `snd_ca0106_proc_reg_read32()`, `snd_ca0106_proc_reg_read16()`, `snd_ca0106_proc_reg_read8()`, `snd_ca0106_proc_reg_read1()`, and `snd_ca0106_proc_reg_read2()`.
- Write callbacks include `snd_ca0106_proc_reg_write32()`, `snd_ca0106_proc_reg_write()`, and `snd_ca0106_proc_i2c_write()`.
- `snd_ca0106_proc_init()` creates the ALSA proc entries.

## Control Flow

`ca0106_main.c` calls `snd_ca0106_proc_init()` only when procfs support is enabled. Initialization creates a read-only `iec958` entry, read/write `ca0106_reg32`, read-only `ca0106_reg16` and `ca0106_reg8`, read/write indexed register range `ca0106_regs1`, write-only-style `ca0106_i2c`, and read-only indexed register range `ca0106_regs2`.

Reading `iec958` first reads `SAMPLE_RATE_TRACKER_STATUS`, prints lock/validity and estimated sample rate, and if SPDIF is locked reads `SPDIF_INPUT_STATUS` and decodes the IEC958 channel status. Direct register dumps read the first `0x20` bytes at 32-, 16-, or 8-bit widths under `emu_lock`. Indexed register dumps read channels 0 through 3 for register ranges `0x00..0x3f` and `0x40..0x7f`.

Write handlers parse hex text lines from proc input. Direct 32-bit writes accept registers below `0x40` and write aligned dword offsets under lock. Indexed writes accept register numbers below `0x80` and channel IDs up to 3, then call `snd_ca0106_ptr_write()`. I2C writes parse register/value pairs and call `snd_ca0106_i2c_write()`.

## Dependencies

This file depends on ALSA info/proc helpers, ALSA IEC958 constants from `asoundef.h`, Linux I/O and locking helpers, and CA0106 shared state plus pointer/I2C helpers from `ca0106.h`.

## Integration Points

- Built only when the Makefile includes `ca0106_proc.o` through `CONFIG_SND_PROC_FS`.
- Called from `ca0106_main.c` after card, hardware, mixer, and MIDI setup.
- Uses the same `snd_ca0106_ptr_read/write()` register access path as PCM, mixer, and init code, so proc diagnostics reflect live hardware state.
- The `iec958` entry complements mixer IEC958 controls by showing input-side lock and channel-status decode.

## Risks

Proc write entries can alter live hardware registers and I2C ADC state, so they are diagnostic and potentially disruptive. The I2C write guard uses a permissive condition on register or value range, which may allow one out-of-range field when the other is in range. Register dumps race conceptually with normal playback/capture state even though individual direct reads are locked. IEC958 sample-rate estimation is derived from tracker bits and assumes the 48 kHz base calculation used in this driver.

## Test/Build Signals

Build signals include successful compilation only in `CONFIG_SND_PROC_FS` builds and no unresolved `snd_ca0106_proc_init()` reference in non-proc builds. Runtime signals include visible ALSA proc entries, sensible `iec958` lock/rate/status output with SPDIF input, direct and indexed register dumps without faults, and write entries changing only the requested registers while normal PCM/mixer operation remains stable.

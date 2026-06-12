# Research: sources/linux/sound/pci/emu10k1/emufx.c

## Purpose

`emufx.c` manages the EMU10K1/EMU10K2 FX8010 DSP engine. It builds the default DSP microcode for SB Live and Audigy-family chips, exposes a hwdep ioctl interface for userspace microcode/GPR/TRAM/PCM management, creates dynamic ALSA mixer controls backed by DSP GPRs, handles FX8010 interrupt callbacks, manages external TRAM allocation, and saves/restores DSP state for suspend and resume.

## Important APIs/Data Structures

- The `high_res_gpr_volume` module parameter changes generated GPR volume control ranges from 0..100 to a 31-bit style range for supported controls.
- Translation tables `bass_table`, `treble_table`, `db_table`, and `onoff_table` convert ALSA control values into DSP coefficients or GPR encodings.
- `struct snd_emu10k1_fx8010_code` is the central microcode exchange object. It carries valid-bit masks and maps for GPRs, TRAM data/address entries, instruction words, and lists of controls to add, delete, or list.
- `struct snd_emu10k1_fx8010_ctl` is the in-kernel representation of a dynamic ALSA control tied to one or more GPRs.
- `struct snd_emu10k1_fx8010_pcm_rec` and `struct snd_emu10k1_fx8010_pcm` describe FX8010 PCM channels, TRAM slots, buffer sizes, and GPRs used by DSP-driven PCM playback.
- Public driver entry points include `snd_emu10k1_init_efx()`, `snd_emu10k1_free_efx()`, `snd_emu10k1_fx8010_tram_setup()`, `snd_emu10k1_fx8010_new()`, `snd_emu10k1_fx8010_register_irq_handler()`, `snd_emu10k1_fx8010_unregister_irq_handler()`, and PM helpers under `CONFIG_PM_SLEEP`.
- The hwdep ioctl path handles `SNDRV_EMU10K1_IOCTL_*` commands from the EMU10K1 UAPI.

## Control Flow

Initialization begins in `snd_emu10k1_init_efx()`, which initializes the FX IRQ lock and dynamic GPR control list, then dispatches to `_snd_emu10k1_audigy_init_efx()` for Audigy-class chips or `_snd_emu10k1_init_efx()` for earlier EMU10K1 chips. Both builders allocate an `snd_emu10k1_fx8010_code`, carve a single backing allocation into GPR, TRAM data, TRAM address, and instruction regions, mark initial resources valid for clearing, generate instruction words through `OP()` or `A_OP()`, populate default GPR values, define dynamic mixer controls, and finally call `snd_emu10k1_icode_poke(..., true)` to stop the DSP, program the new state, add controls, and restart the DSP.

`snd_emu10k1_icode_poke()` serializes with `emu->fx8010.lock`, verifies requested control deletions/additions, updates the DSP program name, single-steps/stops the processor, deletes requested controls, pokes GPRs, TRAM, and instruction memory, adds or overwrites ALSA controls, then resumes DSP execution. The inverse `snd_emu10k1_icode_peek()` reads GPRs, TRAM, instruction memory, and dynamic control metadata back to an ioctl structure.

Dynamic controls flow through `snd_emu10k1_add_controls()`. It copies each requested control descriptor from kernel or userspace format, validates interface/name/translation, creates or updates an ALSA `snd_kcontrol`, stores private `snd_emu10k1_fx8010_ctl` state, optionally attaches a bounded TLV blob, links the control into `emu->fx8010.gpr_ctl`, and calls `snd_emu10k1_gpr_ctl_put()` to write the initial values into hardware GPRs. Control put converts user values through the selected translation mode, including volume lookup tables and bass/treble coefficient writes.

The hwdep device is created by `snd_emu10k1_fx8010_new()`. Its ioctl handler reports protocol version and DSP resource names, accepts privileged code pokes and TRAM setup/stop/continue/debug commands, permits code and PCM peeks, and updates FX8010 PCM descriptors through `snd_emu10k1_ipcm_poke()`. PCM descriptor writes reject out-of-range substreams, use `array_index_nospec()`, reject non-stereo custom PCM, and refuse changes while the target FX PCM stream is open.

FX IRQ handlers are registered into a linked list protected by `emu->fx8010.irq_lock`. The first registration enables `INTE_FXDSPENABLE` and installs `emu->dsp_interrupt`; unregistering the last handler disables that interrupt and clears the callback. The dispatch path checks each handler's running GPR for the high status bits, invokes the callback, and resets the running GPR.

TRAM setup locks the tank cache, resets tank base/size registers, frees any old external TRAM DMA buffer, allocates a new device DMA buffer for requested sample capacity, writes `TCB` and `TCBS`, and unlocks the cache. PM suspend saves all GPRs, TRAM data/address registers, and instruction memory; resume reprograms external TRAM, stops the DSP, restores GPRs/TRAM/code, and then resumes the DSP state.

## Dependencies

This file depends on ALSA core controls, hwdep, TLV, EMU10K1 private and UAPI structures, PCI/DMA allocation, userspace copy helpers, capability checks, mutexes, spinlocks, `array_index_nospec()`, `udelay()`, `vmalloc()`, and the driver's low-level register helpers such as `snd_emu10k1_ptr_read()`, `snd_emu10k1_ptr_write()`, and interrupt enable/disable helpers. It relies on chip capability fields including `audigy`, `emu_model`, `spk71`, `ca0108_chip`, and `spdif_bug` to select code generation and routing.

## Integration Points

`emu10k1.c` calls `snd_emu10k1_init_efx()` during card setup and `snd_emu10k1_fx8010_new()` to expose the FX8010 hwdep node. The generated controls integrate with the ALSA mixer namespace and are later cleaned up through each control's private-free callback. FX8010 PCM descriptors integrate with the driver's FX PCM implementation through `emu->fx8010.pcm[]`. The FX IRQ hook integrates with the main card interrupt handler through `emu->dsp_interrupt`. External TRAM setup uses PCI DMA memory and hardware tank cache registers. PM helpers are called by the card suspend/resume path when sleep support is enabled.

## Risks

The file is high risk because it combines userspace-controlled DSP programming with direct hardware register writes. Code poke intentionally stops and restarts the DSP; failures between delete, GPR/TRAM/code writes, and control addition can leave the runtime partially reprogrammed. Dynamic control validation must reject bad interfaces, duplicate IDs, malformed TLV sizes, and invalid translation ranges or ALSA controls can become inconsistent with DSP state. User pointers inside ioctl structures require careful copy semantics; `copy_tlv()` bounds TLV data to `MAX_TLV_SIZE`, and PCM substream indexes use `array_index_nospec()`. GPR/TRAM/code ranges differ between Audigy and non-Audigy chips, so an off-by-one can corrupt unrelated DSP state. External TRAM size calculation and tank cache lock/unlock must match hardware expectations. Suspend/resume assumes PM buffers were allocated and that saved register counts match the current chip class.

## Test/Build Signals

Build signals include clean compilation of `snd-emu10k1.o` with and without `CONFIG_PM_SLEEP`, and with UAPI structures matching the hwdep ioctl implementation. Runtime signals include successful default DSP initialization on SB Live and Audigy cards, mixer controls appearing with valid TLV data and expected ranges, working PCM playback/capture through generated DSP routing, successful `SNDRV_EMU10K1_IOCTL_INFO`, safe privileged code poke/peek, FX PCM descriptor poke/peek behavior, external TRAM allocation and release, FX DSP interrupt callbacks without storms, and suspend/resume preserving DSP routing, GPR values, TRAM state, and custom microcode.

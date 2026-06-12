# Research: sources/linux/drivers/media/pci/cx88/cx88-alsa.c

## Purpose

This file implements ALSA PCM capture support for the cx2388x PCI function 1 audio DMA engine. It registers a PCI driver for the cx88 audio function, creates an ALSA sound card and PCM capture device, maps user-visible PCM buffers into cx88 RISC DMA programs, handles audio interrupts, and exposes mixer controls for volume, source, DAC mute, and automatic level control.

## Important APIs/Data Structures

- `struct cx88_audio_dev` owns the ALSA card, PCM substream, PCI device, shared `cx88_core`, DMA queue, IRQ, spinlock, period accounting, and active `cx88_audio_buffer`.
- `struct cx88_audio_buffer` stores bytes-per-line, RISC memory, virtual buffer address, scatterlist, scatterlist length, and page count for one PCM DMA area.
- `_cx88_start_audio_dma()` and `_cx88_stop_audio_dma()` program the SRAM audio channel, RISC start address, interrupt mask, DMA control bits, and PCI interrupt mask.
- ALSA callbacks include `snd_cx88_pcm_open()`, `snd_cx88_close()`, `snd_cx88_hw_params()`, `snd_cx88_hw_free()`, `snd_cx88_prepare()`, `snd_cx88_card_trigger()`, `snd_cx88_pointer()`, and `snd_cx88_page()`.
- Mixer controls are defined through `snd_kcontrol_new` structures for volume, DAC switch, source switch, and ALC switch.
- PCI binding is through `cx88_audio_pci_tbl`, `cx88_audio_initdev()`, `cx88_audio_finidev()`, and `cx88_audio_pci_driver`.

## Control Flow

- Module loading registers `cx88_audio_pci_driver`; matching PCI audio functions call `cx88_audio_initdev()`.
- Probe obtains the shared `cx88_core`, allocates an ALSA card, creates `cx88_audio_dev`, requests the IRQ, creates the PCM capture device, adds mixer controls, and registers the card.
- PCM open configures hardware constraints and records the active substream. `hw_params` allocates and maps the DMA buffer, while `prepare` builds the RISC program for the current period layout.
- ALSA trigger start/resume/pause-release calls `_cx88_start_audio_dma()`; stop/suspend/pause-push calls `_cx88_stop_audio_dma()`.
- `cx8801_irq()` reads PCI/audio interrupt status, masks handled bits, calls `cx8801_aud_irq()`, and acknowledges interrupts. The audio IRQ handler advances period count on RISC interrupts and calls `snd_pcm_period_elapsed()`.
- Device removal unregisters the ALSA card, releases IRQ resources, frees DMA mappings, and drops the shared cx88 core reference.

## Dependencies

- Local dependencies are `cx88.h` and `cx88-reg.h`, including SRAM channel descriptions and register macros.
- ALSA dependencies include sound core, PCM, PCM params, controls, init values, and TLV support.
- Kernel dependencies include PCI, interrupt handling, vmalloc, DMA mapping, delays, device model, and slab allocation.
- The file uses shared cx88 core exports such as `cx88_core_get()`, `cx88_core_put()`, `cx88_sram_channel_setup()`, and RISC buffer helpers.
- WM8775 media I2C definitions are used for board-specific volume behavior.

## Integration Points

- The driver binds only to the cx88 audio PCI function IDs listed in `cx88_audio_pci_tbl`.
- ALSA userspace integrates through the created PCM capture device and mixer controls.
- The shared `cx88_core` links this audio function with board configuration, MMIO registers, and the analog video side of the card.
- The code checks audio DMA state so analog core audio DMA and ALSA-managed downstream RISC DMA do not blindly overwrite each other.
- Mixer writes may call into V4L2/I2C subdevices through the cx88 core depending on board audio topology.

## Risks

- DMA setup spans ALSA buffer allocation, scatterlist mapping, RISC program generation, SRAM setup, and interrupt enabling. Failure handling must unwind every piece to avoid leaked coherent memory or stale mappings.
- Period accounting depends on hardware general-purpose counters and interrupt status. Lost or repeated IRQ handling can desynchronize ALSA pointer reporting from actual DMA.
- `_cx88_start_audio_dma()` manipulates global audio DMA registers shared with non-ALSA audio paths, so coexistence with analog audio detection is delicate.
- Mixer controls include board-specific WM8775 behavior; incorrect routing can expose controls that write the wrong hardware.
- IRQ handlers loop with a maximum iteration guard. Persistent unacknowledged status bits indicate a hardware or mask problem and can produce noisy interrupts.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_CX88_ALSA` should compile `cx88-alsa.o` and link against ALSA PCM/control APIs plus shared cx88 symbols.
- Probe signal: supported systems should expose an ALSA capture card with module parameters `index`, `id`, `enable`, and `debug`.
- Runtime signal: opening the PCM capture device, setting hardware parameters, starting capture, and observing period elapsed callbacks exercises the DMA path.
- Diagnostic signal: debug output from IRQ and DMA start/stop paths helps verify RISC interrupts, PCI interrupt masks, and buffer sizes.
- Regression signal: suspend/resume or repeated open/close cycles should not leave DMA running or leak mapped buffers.

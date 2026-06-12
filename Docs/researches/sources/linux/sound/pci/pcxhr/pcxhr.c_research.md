# Research: sources/linux/sound/pci/pcxhr/pcxhr.c

## Purpose

This is the main ALSA PCI driver file for Digigram PCXHR-compatible cards. It defines supported PCI IDs and board parameters, creates one ALSA card per logical chip, manages PCM open/prepare/trigger/pointer callbacks, handles sample clock selection, creates proc diagnostics, and owns PCI probe/remove resource lifetime.

## Important APIs/Data Structures

- Module parameters `index`, `id`, `enable`, and `mono` control ALSA card numbering, card IDs, per-device enablement, and capture mode.
- `pcxhr_ids` maps PLX/vendor/subdevice IDs to internal board enum values; `pcxhr_board_params` maps those enum values to board name, playback/capture chip counts, firmware set, and firmware number.
- Clock helpers include `pcxhr_pll_freq_register()`, `pcxhr_get_clock_reg()`, `pcxhr_sub_set_clock()`, exported `pcxhr_set_clock()`, and exported `pcxhr_get_external_clock()`.
- PCM flow is implemented by `pcxhr_open()`, `pcxhr_close()`, `pcxhr_hw_params()`, `pcxhr_prepare()`, `pcxhr_trigger()`, `pcxhr_stream_pointer()`, and the `pcxhr_ops` table.
- Driver object creation and teardown are handled by `pcxhr_create_pcm()`, `pcxhr_create()`, `pcxhr_free()`, `pcxhr_probe()`, and `pcxhr_remove()`.

## Control Flow

Probe enables the PCI device, sets 32-bit DMA, allocates a shared `pcxhr_mgr`, derives board capabilities from `pcxhr_board_params`, requests PCI regions and a threaded IRQ, initializes locks, allocates a reusable RMH buffer, creates one or more ALSA card/chip objects, registers initial proc entries, allocates the hostport DMA buffer, and calls `pcxhr_setup_firmware()`. Firmware setup later creates PCM devices and mixer controls once the DSP is running.

PCM open chooses playback or capture stream state, applies hardware constraints, locks rates to an existing stream or detected external clock, records runtime private data, and increments the shared sample-rate reference count. Prepare programs the clock on the first active stream and starts the DSP timer. Trigger either starts one stream directly or schedules all linked streams, stops affected pipes, rewrites formats and DMA buffer addresses, starts streams, then starts the pipes synchronously. Close releases stream ownership and stops the DSP timer when the last stream closes.

Clock control routes HR stereo cards to `hr222_*` helpers and other boards through RMH commands that set PLL/quartz/external clock selectors, codec speed ratio, output mute state, and DSP timer interrupt period. Proc readers expose firmware version, DSP resource/cpu load, error counters, sync sources, optional HR222 GPIO, and LTC status.

## Dependencies

This file depends on `pcxhr.h` for manager/chip/stream state, `pcxhr_core.h` for RMH commands, pipe state, IRQ handlers, and IO register constants, `pcxhr_hwdep.h` for firmware setup/reset, `pcxhr_mixer.h` for mixer creation after firmware load, and `pcxhr_mix22.h` for HR222-specific clock/GPIO/LTC paths. It also relies on Linux PCI, DMA, IRQ, mutex, and ALSA core/PCM/proc APIs.

## Integration Points

The exported `pcxhr_create_pcm()`, `pcxhr_set_clock()`, and `pcxhr_get_external_clock()` are used by firmware setup and mixer controls. `module_pci_driver(pcxhr_driver)` registers the PCI entry point. `request_threaded_irq()` connects the top-half and threaded IRQ handlers implemented in `pcxhr_core.c`. ALSA cards are registered once at initial probe and again after firmware-created devices are added.

## Risks

Sample rate is shared across all logical cards in a manager, so incorrect `ref_count_rate` or external-clock handling can reject valid opens or allow incompatible streams. Linked trigger start is multi-step and must preserve format/buffer state after pipe stop; errors in the middle leave stream statuses sensitive. The code assumes 32-bit DMA and a 2 MB DSP buffer limit while allocating 32 KiB PCM buffers. Board parameter mismatches can load the wrong firmware set or expose invalid clock/source controls.

## Test/Build Signals

Build coverage should include `CONFIG_SND_PCXHR` with all companion objects. Runtime signals include successful PCI probe for supported IDs, firmware files loading, one ALSA card per expected chip, PCM devices created after DSP setup, proc `info`/`sync`/`ltc` entries reporting firmware state, stable PCM playback/capture start/stop including linked streams, and correct behavior when external clock is selected before stream open.

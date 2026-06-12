# Research: sources/linux/sound/pci/emu10k1/emumixer.c

## Purpose

`emumixer.c` builds the ALSA mixer surface for EMU10K1, Audigy, P16V, and E-MU 1010/1616/0404 variants. It attaches optional AC97 mixers, removes or renames controls that do not match the actual board routing, adds PCM send routing/volume controls, exposes IEC958 and shared analog/digital output controls, configures Audigy I2C ADC controls, and creates E-MU FPGA clock, optical, pad, and source-routing controls.

## Important APIs/Data Structures

- `add_ctls()` creates repeated ALSA controls from a template and a name array, using the array index as `private_value`.
- IEC958 controls use cached `emu->spdif_bits[]` and hardware `SPCS0..2` registers.
- E-MU routing is described by `struct snd_emu1010_routing_info`, which maps source text/register arrays, output destination arrays, input destination arrays, and default source selections for each E-MU model group.
- E-MU pad and clock variants are described by `struct snd_emu1010_pads_info` and `struct snd_emu1010_clock_info`.
- `snd_emu10k1_pcm_mixer` arrays in `emu->pcm_mixer[]` and `emu->efx_pcm_mixer[]` back per-PCM send routing, send volume, and attenuation controls.
- Important public entry point: `snd_emu10k1_mixer(struct snd_emu10k1 *emu, int pcm_device, int multi_device)`.
- Hardware update helpers include `update_emu10k1_fxrt()`, `update_emu10k1_send_volume()`, `snd_emu1010_output_source_apply()`, `snd_emu1010_input_source_apply()`, and `snd_emu1010_apply_sources()`.

## Control Flow

Mixer setup enters `snd_emu10k1_mixer()`. If the card has AC97, it creates an ALSA AC97 bus using the driver's AC97 read/write callbacks, disables VRA, creates the AC97 mixer, applies Audigy defaults where relevant, handles optional AC97 failure on boards where the codec is not mandatory, and removes AC97 controls that do not map to real outputs or captures. STAC9758-based cards get rear AC97 handling and slot programming. Cards without AC97 or with optional AC97 fall back to setting a board-specific mixer name.

After AC97 handling, the function renames board-specific controls to conventional names, applies a few subsystem-specific removals/renames, and adds standard PCM controls. Regular PCM controls cover `EMU10K1 PCM Send Routing`, `EMU10K1 PCM Send Volume`, and `EMU10K1 PCM Volume`; multichannel EFX controls cover `Multichannel PCM Send Routing`, `Multichannel PCM Send Volume`, and `Multichannel PCM Volume`. These controls update cached mixer state and, if a PCM stream is active, immediately write voice routing, send amounts, or volume target registers under `emu->reg_lock`.

For non-E-MU SB Live and Audigy cards, the setup adds IEC958 playback mask/default controls backed by `emu->spdif_bits[]` and `SPCS` registers. It also adds the appropriate shared analog/digital output jack control unless the E-MU model path suppresses it. Audigy shared output controls manipulate Audigy GPIO and `HCFG_GPOUT0`, with inversion handled through card capabilities. P16V-capable boards call `snd_p16v_mixer()`.

When `emu->card_capabilities->emu_model` is set, the mixer initializes E-MU 1010-family routing. It selects the variant with `emu1010_idx()`, maps default FPGA destination-source registers into source indexes, applies all output and input sources while holding the FPGA lock, then adds clock source, clock fallback, ADC pad, DAC pad, optical mode, and source-routing controls. Clock source changes update cached word-clock state, call `snd_emu1010_update_clock()`, mute the FPGA, write the new word-clock source, wait for the DLL to settle, and unmute.

For Audigy boards with I2C ADCs, the mixer adds capture source and per-source volume controls. Changing capture source mutes the ADC mux, toggles GPIO source selection, applies cached attenuation for the new source, then unmutes the selected mux source. Capture volume writes update the active WM8775 attenuation registers only when the changed source is currently selected.

## Dependencies

The file depends on ALSA control, AC97, and TLV APIs; `sound/emu10k1.h` state and register helpers; E-MU FPGA helpers; Audigy I2C helpers; P16V mixer code via `p17v.h`; Linux delay/sleep helpers; and driver chip-capability metadata. It relies on lock helpers for `emu->emu_lock`, `emu->reg_lock`, and `snd_emu1010_fpga_lock`, plus card-specific fields such as `audigy`, `ecard`, `emu_model`, `i2c_adc`, `adc_1361t`, `ca0151_chip`, `no_adat`, and shared-S/PDIF inversion flags.

## Integration Points

`emu10k1.c` calls `snd_emu10k1_mixer(emu, 0, 3)` after core device, PCM, and DSP setup. The controls created here integrate with active PCM streams through `emu->pcm_mixer[]`, `emu->efx_pcm_mixer[]`, and `mix->epcm`, so mixer changes can update already allocated voices. E-MU source controls integrate with FPGA destination/source writes and clock management in the main driver. AC97 setup integrates with the generic ALSA AC97 mixer but prunes the exposed controls to fit real board wiring. I2C controls integrate with Audigy ADC routing and gain hardware.

## Risks

The largest risk is board-specific routing mismatch. This file contains many capability and subsystem conditionals; incorrect capability data can expose dead controls, remove needed controls, or program the wrong FPGA/GPIO path. PCM mixer controls update live voices under locks, so voice lifetime and `mix->epcm` state must remain synchronized with PCM allocation/free paths. E-MU routing tables must keep text arrays, register arrays, default arrays, and counts aligned; the file uses `static_assert()` for source arrays, but model-specific count mistakes can still break routing. Clock-source changes mute/unmute hardware and sleep for stabilization, so locking and ordering matter. Shared S/PDIF output touches both Audigy `A_IOCFG` and generic `HCFG`, with inversion and I2C ADC exceptions. AC97 control removal/renaming is name-based and can fail silently when codec controls differ.

## Test/Build Signals

Build signals include successful compilation of `snd-emu10k1.o` with AC97, P16V, Audigy, and E-MU capability paths, and no array-size assertion failures for routing tables. Runtime signals include correct mixer names, expected AC97 control pruning/renaming, valid PCM and multichannel PCM controls on the right ALSA device numbers, live updates to routing/send volume/attenuation during playback, IEC958 controls updating S/PDIF channel status registers, analog/digital jack switches toggling real output routing, P16V mixer creation on supported cards, E-MU clock/source/optical/pad controls appearing only where applicable, FPGA routing applying defaults, and I2C ADC capture source/volume controls changing capture hardware without stale gain.

# Research: sources/linux/sound/pci/oxygen/xonar_dg_mixer.c

## Purpose
This file implements Xonar DG/DGX-specific ALSA mixer controls and defines `model_xonar_dg`, the `struct oxygen_model` consumed by the generic Oxygen driver.

## Important APIs/Data Structures
Important controls include analog output selection, headphone playback volume/switch, per-source capture volumes, capture source selection, and ADC high-pass filter. `dg_controls` holds the ALSA templates, TLV scales describe headphone and PGA ranges, and `model_xonar_dg` wires common Oxygen callbacks to DG hardware functions.

## Control Flow
Mixer put callbacks validate user values, lock `chip->mutex`, update `struct dg`, write CS4245 shadow registers through `cs4245_write_spi()`, and adjust GPIO/routing as needed. `dg_mixer_init()` applies initial output and input state, updates DAC routing, then registers all DG controls. The model control filter hides common master playback controls because the DG uses dedicated headphone controls and no common DAC mixer channels.

## Dependencies
The file depends on `oxygen.h`, `xonar_dg.h`, `cs4245.h`, ALSA control/TLV APIs, and hardware helpers implemented in `xonar_dg.c`.

## Integration Points
The model integrates with `oxygen.c` for PCI selection, `oxygen_mixer.c` for common control filtering, and `oxygen_pcm.c` for DAC/ADC parameter callbacks.

## Risks
Several controls update shadow state before or while writing hardware; failed SPI writes can desynchronize UI and codec. Output selection also affects DAC mute/routing, so control ordering matters. Input volume arrays rely on capture-source enum values.

## Test/Build Signals
Build signal is successful `snd-oxygen` compilation with `model_xonar_dg` resolved. Runtime signals include visible DG-specific controls, working output mode switching, headphone volume/mute, capture source selection, and HPF toggle.

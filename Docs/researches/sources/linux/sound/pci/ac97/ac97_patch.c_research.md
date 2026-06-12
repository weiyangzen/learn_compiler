# Research: sources/linux/sound/pci/ac97/ac97_patch.c

## Purpose

`ac97_patch.c` contains codec-specific patch hooks for the ALSA AC'97 layer. The generic AC'97 mixer builder detects capabilities and then calls these patch functions to correct vendor quirks, add extra mixer controls, override TLV scales, alter reported capabilities, install resume hooks, and update jack routing for codecs whose vendor registers do not match the base AC'97 model.

The file is organized as a long collection of small codec-family sections. Major families include Yamaha YMF7x3, Wolfson WM97xx, SigmaTel STAC97xx, Cirrus/Conexant, Analog Devices AD18xx/AD19xx, Realtek ALC20x/65x/85x, Aztech AZF3328, C-Media CM97xx, VIA VT161x, IT2646, Si3036, and LM4550.

## Important APIs/Data Structures

- `patch_build_controls()` adds arrays of `struct snd_kcontrol_new` controls to `ac97->bus->card` after wrapping each template with `snd_ac97_cnew()`.
- `struct snd_ac97_build_ops` instances connect codec hooks such as `.build_specific`, `.build_3d`, `.build_spdif`, `.build_post_spdif`, `.resume`, and `.update_jacks`.
- Shared control macros from `ac97_patch.h` are used heavily: `AC97_SINGLE`, `AC97_PAGE_SINGLE`, `AC97_DOUBLE`, and `AC97_ENUM`.
- Shared channel/jack helpers track `ac97->channel_mode` and `ac97->indep_surround`: `is_surround_on()`, `is_clfe_on()`, `is_shared_surrout()`, `is_shared_clfeout()`, `is_shared_linein()`, and `is_shared_micin()`.
- AD-specific state lives in `ac97->spec.ad18xx`, including detected IDs, chained/unchained masks, codec configuration, PCM register mirrors, and jack-routing flags.
- `reset_tlv()` rewrites existing mixer TLV metadata for controls whose hardware scale differs from the generic default.
- `ac97_update_bits_page()` protects page changes with `ac97->page_mutex`, writes a vendor page, updates a register, and restores the previous page.

## Control Flow

The generic AC'97 code calls one patch function for a matched codec ID. Each patch function typically sets `ac97->build_ops`, modifies flags/capability fields, seeds vendor registers with `snd_ac97_write_cache()` or `snd_ac97_update_bits()`, and returns zero.

Mixer control construction happens later through build ops. For example, `patch_alc650()` installs `patch_alc650_ops`; its `.build_specific` adds Realtek multichannel and optional IEC958 controls, while `.update_jacks` rewrites shared line-in/mic routing whenever channel mode changes.

Several families layer patch functions. Analog Devices codecs call `patch_ad1881()` to detect chained codecs and then specialize behavior in `patch_ad1885()`, `patch_ad1888()`, `patch_ad1980()`, `patch_ad1985()`, or `patch_ad1986()`. C-Media and Realtek patches similarly share SPDIF and jack-update helpers across nearby models.

Runtime control callbacks validate user enum/boolean values, translate them to vendor bitfields, and write through ALSA AC'97 helpers. Channel mode and surround jack mode callbacks update cached software state first, then invoke `ac97->build_ops->update_jacks()` when present.

## Dependencies

- Includes only `ac97_local.h` and `ac97_patch.h`, but relies on many AC'97 constants, IDs, capability flags, and helper functions declared through those headers.
- Depends on ALSA control APIs such as `snd_ctl_add()`, `snd_ctl_find_id_mixer()`, `snd_ctl_make_virtual_master()`, and `snd_ctl_add_followers()`.
- Uses AC'97 register helpers including `snd_ac97_read()`, `snd_ac97_write_cache()`, `snd_ac97_update_bits()`, `snd_ac97_update()`, and PM restore helpers under `CONFIG_PM`.
- Depends on `struct snd_ac97` fields populated by the generic codec layer: `id`, `ext_id`, `caps`, `scaps`, `flags`, `rates`, `regs`, `subsystem_vendor`, `subsystem_device`, and `bus`.

## Integration Points

- Integrated by the AC'97 codec ID dispatch path, which selects functions such as `patch_alc650()`, `patch_ad1985()`, or `patch_vt1616()` based on detected codec IDs.
- Build ops are consumed by the generic mixer construction path to add family-specific controls after base controls exist.
- `update_jacks` hooks integrate with the generic "Channel Mode" and "Surround Jack Mode" controls in this file, letting one user-facing control drive many vendor-specific jack mux bits.
- PM hooks integrate with AC'97 suspend/resume; AD18xx restore logic reselects chained codecs and restores per-codec registers.
- SPDIF hooks integrate with generic IEC958 controls by adding source, route, output-pin, mute, and capture-monitor controls for codecs with nonstandard digital paths.

## Risks

- Vendor register bitfields are model-specific and often undocumented; a small mask error can break analog output, SPDIF, or jack sensing for only one board revision.
- Page switching is fragile. Any path that writes vendor-page registers without restoring `AC97_INT_PAGING` can corrupt unrelated controls.
- Some controls rely on subsystem allowlists/denylists. Missing board IDs may expose broken jack-sense controls or select the wrong pin function.
- `patch_ad1986_specific()` passes `ARRAY_SIZE(snd_ac97_ad1985_controls)` while building `snd_ac97_ad1986_controls`; the arrays currently appear the same size, but this is a maintenance hazard.
- Several patches force capabilities such as SPDIF or AC'97 revision bits when hardware does not advertise them. Those overrides are necessary quirks but can mislead generic code if applied to the wrong ID.

## Test/Build Signals

- Build coverage requires compiling the ALSA AC'97 codec support that includes this file and `ac97_patch.h`.
- Runtime signal is mixer creation without `snd_ctl_add()` failures for patched codecs and correct appearance of codec-specific controls.
- Functional signal includes channel mode changes causing the expected vendor register changes through `.update_jacks`.
- SPDIF signal includes accepted sample rates and route/source controls matching the codec-specific constraints.
- PM signal for AD codecs is successful suspend/resume with restored chained codec routing and mixer state.

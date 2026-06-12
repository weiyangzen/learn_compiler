# Research: sources/linux/sound/soc/codecs/rt722-sdca.h

## Purpose
This header defines RT722 SDCA private state, DMIC-control metadata, vendor register indices, SDCA function/entity/control/channel IDs, sample-rate indexes, jack-detect/version enums, and exported APIs used by the RT722 codec core and SoundWire wrapper.

## Important APIs/Data Structures
`struct rt722_sdca_priv` stores the combined regmap, component/slave pointers, bus parameters, initialization flags, calibration and interrupt locks, SDCA interrupt status, jack delayed works, jack type/source, FU0F/FU1E mute mirrors, and hardware version ID. `struct rt722_sdca_dmic_kctrl_priv` describes multichannel DMIC gain controls.

Exported APIs are `rt722_sdca_io_init()`, `rt722_sdca_init()`, `rt722_sdca_index_write()`, `rt722_sdca_index_read()`, and `rt722_sdca_jack_detect()`. Macros define vendor NIDs, vendor indices for jack, calibration, amp, HID, floating controls, combo-jack status bits, calibration bits, EAPD values, HID buffer addresses, function numbers, SDCA entities/controls/channels, supported sample-rate indexes, and `FUNCTION_NEEDS_INITIALIZATION`.

## Control Flow
The header does not run code, but it defines the address and state contract for `rt722-sdca.c` and `rt722-sdca-sdw.c`. The SoundWire wrapper uses private-state fields for interrupt masking and delayed work cleanup. The codec core uses enums to select DAIs and version-specific initialization paths.

## Dependencies
It includes PM, regmap, SoundWire, ASoC, and workqueue headers because the private state embeds those types. Its constants are consumed by the RT722 codec core, SDW wrapper, and regmap default table.

## Integration Points
The DAI enum maps to machine-driver links and SoundWire ports. SDCA function/entity/control constants form `SDW_SDCA_CTL()` addresses used in controls, DAPM events, regmap defaults, function-status checks, and sample-rate programming. Jack and HID constants support ALSA jack/button reporting.

## Risks
RT722 has many vendor-index constants sharing a single combined regmap; incorrect addresses or bit masks can affect unrelated hardware blocks. Version enum values must match product bits read during I/O init. The externally declared `rt722_sdca_jack_detect()` must remain consistent with the implementation and any machine-driver expectations.

## Test/Build Signals
Compilation validates struct/prototype consistency across the RT722 C files. Runtime validation should cover DAI IDs, function-status initialization, version-specific presets, jack/HID constants, calibration bit handling, sample-rate controls, and exported index read/write helpers.

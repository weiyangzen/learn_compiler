# Research: sources/linux/sound/soc/soc-ops.c

## Purpose
`soc-ops.c` implements generic ALSA control callbacks used by ASoC codecs, components, and topology-created controls. It converts between user-facing mixer values and component register fields for enums, volume controls, byte arrays, signed multi-register values, and strobe controls.

## Important APIs/Data Structures
- Enum callbacks: `snd_soc_info_enum_double()`, `snd_soc_get_enum_double()`, and `snd_soc_put_enum_double()` operate on `struct soc_enum`.
- Volume callbacks: `snd_soc_info_volsw()`, `snd_soc_get_volsw()`, `snd_soc_put_volsw()`, and SX variants operate on `struct soc_mixer_control`.
- `snd_soc_limit_volume()` sets `platform_max` for an existing volume control and clips current hardware state.
- Bytes callbacks: `snd_soc_bytes_info()`, `snd_soc_bytes_get()`, `snd_soc_bytes_put()`, `snd_soc_bytes_info_ext()`, and `snd_soc_bytes_tlv_callback()` operate on `struct soc_bytes` and `struct soc_bytes_ext`.
- XR/SX callbacks: `snd_soc_info_xr_sx()`, `snd_soc_get_xr_sx()`, and `snd_soc_put_xr_sx()` operate on `struct soc_mreg_control`.
- Strobe callbacks: `snd_soc_get_strobe()` and `snd_soc_put_strobe()` read or pulse a single register bit.

## Control Flow
Enum get reads the component register, extracts left and optional right fields, converts register values to enum item indexes, and returns them through ALSA control storage. Enum put validates item indexes, converts them back to register values, builds a combined mask, and updates the component register.

Volume helpers share internal conversion functions. Info callbacks choose boolean versus integer metadata, account for stereo layout, and cap max with `platform_max`. Get callbacks read one or two registers, sign-extend or SX-adjust as required, apply min/max and inversion, and return normalized control values. Put callbacks validate control values against zero, platform max, and logical max, convert values back to register fields, and update one register or separate left/right registers.

Bytes get/put use regmap raw reads and writes. When a mask is present, get hides masked bits from userspace and put preserves masked hardware bits by reading the current register and merging parsed-endian values into a copied user buffer. Extended bytes controls expose a TLV callback that delegates reads and writes to driver-provided handlers.

XR/SX get builds a signed value across multiple component registers, applies sign extension and optional inversion, and returns one integer. XR/SX put validates range, handles inversion, splits the bitfield across registers, and updates each register while preserving the change flag. Strobe put writes the requested bit level and then immediately writes the opposite level.

## Dependencies
- ALSA control core types and TLV access flags.
- ASoC component register access helpers, including `snd_soc_component_read()` and `snd_soc_component_update_bits()`.
- Regmap raw IO and endian parsing for bytes controls.
- Common kernel helpers such as `GENMASK`, `BIT`, `sign_extend32`, `clamp`, and managed cleanup attributes.

## Integration Points
- Codec and component drivers reference these callbacks in `struct snd_kcontrol_new` definitions.
- `soc-topology.c` binds topology control operation IDs to these callbacks for standard controls.
- User-space mixers see the metadata and values produced by these callbacks through ALSA control ioctls.
- `snd_soc_limit_volume()` is a card-level policy hook for machine drivers that need to cap a named mixer.

## Risks
- Mask width calculations depend on valid `min`, `max`, and `sign_bit` fields in `struct soc_mixer_control`.
- Signed and SX conversion paths are subtle because user values, register encodings, inversion, and platform caps are all applied in different stages.
- Bytes controls must preserve masked bits and account for regmap value endianness; unsupported value widths return `-EINVAL`.
- `snd_soc_limit_volume()` mutates the control's `platform_max` and writes clipped values immediately.
- Strobe controls intentionally perform two writes for one user request, which can trigger side effects in hardware.

## Test/Build Signals
- `soc-ops-test.c` provides KUnit coverage for `volsw` and `volsw_sx` info/get/put behavior.
- Build coverage should include regmap-backed components, topology controls, and drivers using enum, bytes, XR/SX, and strobe helpers.
- Runtime signals include correct ALSA mixer info, expected register bit updates, and error returns for out-of-range values.

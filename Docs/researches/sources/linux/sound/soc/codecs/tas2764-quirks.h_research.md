# Research: sources/linux/sound/soc/codecs/tas2764-quirks.h

## Purpose

`tas2764-quirks.h` contains TAS2764 register sequences and helper logic for hardware-specific initialization and power-control quirks, especially Apple-oriented TAS2764/SN012776 behavior. It is included directly by `tas2764.c` after `struct tas2764_priv` is defined.

## Important APIs and Data Structures

- Quirk bit macros include `TAS2764_NOISE_GATE_DISABLE`, `TAS2764_CONV_VBAT_PVDD_MODE`, `TAS2764_DMOD_RST`, `TAS2764_UNK_SEQ0`, `TAS2764_APPLE_UNK_SEQ1`, `TAS2764_APPLE_UNK_SEQ2`, `TAS2764_THERMAL_TH1_DISABLE`, and `TAS2764_SHUTDOWN_DANCE`.
- Each quirk has a `static const struct reg_sequence` array with specific register writes.
- `tas2764_pre_shutdown_seq[]` and `tas2764_post_shutdown_seq[]` wrap a special shutdown transition.
- `tas2764_do_quirky_pwr_ctrl_change()` applies the pre/post shutdown sequence when changing from active/mute to shutdown.
- `tas2764_quirk_init_sequences[]` groups initialization sequences for indexed application by the main driver.

## Control Flow

At initialization, `tas2764.c` can select one or more sequence arrays from `tas2764_quirk_init_sequences[]` and apply them through `regmap_multi_reg_write()`. During power control, the helper checks the current power state and only performs the shutdown dance when transitioning to shutdown from mute or active. It writes the pre-shutdown sequence, updates `TAS2764_PWR_CTRL`, writes the post-shutdown sequence, and finally writes the requested target state.

## Dependencies

This header depends on `linux/regmap.h`, `tas2764.h`, and the private `struct tas2764_priv` plus component/regmap fields from `tas2764.c`. It uses the TAS2764 page/register macro and `snd_soc_component_read_field()`/`snd_soc_component_update_bits()` through the including C file context.

## Integration Points

The only integration point is direct inclusion in `tas2764.c`. The main driver uses the sequence table in `tas2764_apply_init_quirks()` and uses the power-control helper from `tas2764_update_pwr_ctrl()`.

## Risks

Many sequences write undocumented or explicitly unknown register locations. Ordering is important for shutdown transitions, and the helper currently performs a final generic power-control write after the special sequence. The quirk bitmask and sequence table order must stay synchronized with callers that iterate by bit position.

## Test and Build Signals

Build signals are successful compilation when included from `tas2764.c`; this header is not standalone. Runtime signals include successful multi-register writes during codec probe, no regmap failures on undocumented pages, correct shutdown behavior on affected hardware, and no regression on non-quirked TAS2764 devices.

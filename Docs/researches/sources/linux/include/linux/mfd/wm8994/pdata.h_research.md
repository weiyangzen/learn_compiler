# Research: sources/linux/include/linux/mfd/wm8994/pdata.h

## Purpose

`pdata.h` defines board/platform data for WM8994-family MFD and codec integration. It describes regulator setup, GPIO defaults, IRQ configuration, codec tuning tables, microphone and jack-detection timing, line-output topology, LDO enable behavior, pin pulls, and audio-interface channel-clock limits.

## Important APIs/Data Structures

- Size constants define two LDOs, 11 GPIOs, and three audio interfaces.
- `struct wm8994_ldo_pdata` carries per-LDO `const struct regulator_init_data *init_data`.
- `WM8994_CONFIGURE_GPIO` marks GPIO defaults that should be explicitly configured even when the value is otherwise zero.
- Audio-processing table sizes include DRC, EQ/ReTune Mobile, WM8958 MBC, VSS HPF, VSS, and enhanced EQ register counts.
- Tuning structures include `wm8994_drc_cfg`, `wm8994_retune_mobile_cfg`, `wm8958_mbc_cfg`, `wm8958_vss_hpf_cfg`, `wm8958_vss_cfg`, and `wm8958_enh_eq_cfg`; each names a configuration and stores fixed-size arrays of 16-bit register values.
- `struct wm8958_micd_rate` describes microphone-detection timing by system clock, idle/non-idle state, start time, and rate fields.
- `struct wm8994_pdata` aggregates GPIO base/defaults, LDO data, IRQ base/flags, all tuning-table arrays and counts, microphone delays, micdet IRQ, microphone bias levels, jack thresholds, external-cap detection option, micbias and MICD range configuration, LDO enable behavior, SPKMODE and CS/ADDR pulls, per-AIF maximum clocked channels, and optional IRQ GPIO.

## Control Flow

This header has no functions. During device probe, platform or board code supplies `struct wm8994_pdata`; the MFD core copies or embeds it, child drivers consume the relevant subsections, and the codec driver exposes table-backed controls using the count/pointer pairs. Runtime microphone detection chooses `struct wm8958_micd_rate` entries based on system clock and idle state, while jack and microphone reporting honor the configured delays and thresholds.

## Dependencies

- Uses `struct regulator_init_data` by pointer without including the regulator machine header directly.
- Uses `u16` and `bool` types but does not include type headers in this file, relying on kernel include context.
- Consumed by `core.h`, which embeds `struct wm8994_pdata` in `struct wm8994`.
- Depends on codec/register code to interpret all 16-bit tuning arrays and ignore enable bits where documented.

## Integration Points

- Regulator child setup uses `ldo[WM8994_NUM_LDO]`.
- GPIO child setup uses `gpio_base` and `gpio_defaults[WM8994_NUM_GPIO]`.
- IRQ setup uses `irq_base`, `irq_flags`, and `irq_gpio`.
- Codec controls consume DRC, ReTune Mobile, MBC, VSS, VSS HPF, enhanced EQ, and microphone-detection rate tables.
- Board electrical design is represented by lineout differential/fedback flags, microphone bias levels, jack thresholds, LDO enable-drive assumptions, SPKMODE pull-up, and CS/ADDR pull-down flags.
- Audio bus integration uses `max_channels_clocked[WM8994_NUM_AIF]`.

## Risks

- Every configuration table is represented as a count plus pointer; mismatched counts, null pointers with nonzero counts, or arrays with wrong register ordering can cause invalid codec programming.
- Fixed-size arrays must match firmware/tool output exactly, especially WM8958 combined MBC and VSS tables.
- Comments say enable bits in DRC and ReTune Mobile configs are ignored; callers should not rely on table data to toggle processing blocks.
- Several fields are bitfields with hardware-specific encodings; invalid jack thresholds, microphone bias levels, or line-output topology flags can produce board-specific audio or detection failures.
- Type dependencies are implicit; standalone parsing or unusual include orders may need prior kernel type declarations.

## Test/Build Signals

- Build coverage comes from WM8994 core and codec drivers that include this platform-data header.
- Static validation should check each `num_*` field matches a valid array pointer and each fixed register array has the expected length.
- Runtime validation should cover regulator constraints, GPIO defaults, IRQ flags, codec tuning control enumeration, microphone/jack detection timing, lineout topology, and AIF channel-clock behavior on representative WM8994, WM8958, and WM1811 boards.

# Research: sources/linux/drivers/media/i2c/sony-btf-mpx.c

## Purpose

`sony-btf-mpx.c` is a V4L2 I2C subdevice driver for the Sony BTF-PG472Z MPX audio processor. It programs country/standard-specific mono, A2, and NICAM register sets and exposes tuner audio mode selection for analog TV audio.

## Important APIs/Data Structures

- `struct sony_btf_mpx` stores the V4L2 subdevice, selected MPX mode index, and current requested tuner audio mode.
- `mpx_audio_modes[]` is the main data table. Each entry defines audio type, mode/source/ACB/prescale/system/volume values for Auto, B/G, I, D/K, and L/L' variants.
- `mpx_write()` writes a 5-byte I2C transaction containing device selector, 16-bit register address, and 16-bit value.
- `mpx_setup()` resets the MPX block, chooses the audio table entry and source-channel mapping for mono/stereo/LANG1/LANG2, writes the full register bundle, and handles A2 forced-mono control.
- `sony_btf_mpx_s_std()` maps V4L2 PAL/SECAM standards to default MPX table offsets.
- `sony_btf_mpx_g_tuner()` and `sony_btf_mpx_s_tuner()` report audio capabilities and apply requested audio mode.

## Control Flow

Probe requires SMBus I2C block functionality, allocates state, initializes the V4L2 I2C subdevice, and defaults to Auto MPX mode with stereo requested. It does not program hardware until the standard or tuner mode callback changes state.

When the video standard changes, `sony_btf_mpx_s_std()` selects a base table index: PAL B/G, PAL I, PAL D/K, or SECAM L. If the base mode changes, it updates state and calls `mpx_setup()`. `mpx_setup()` increments the table index when the requested audio mode is not mono so that A2/NICAM entries are selected after mono entries for each standard group. It then computes the source high byte for mono, stereo, main, or sub-channel selection and writes all processor registers.

When tuner audio mode changes, `sony_btf_mpx_s_tuner()` validates analog TV tuner type, updates `audmode`, and reruns setup. `g_tuner()` advertises norm, stereo, LANG1, and LANG2 capability and returns the requested mode with all subchannel bits set.

Remove unregisters the subdevice.

## Dependencies

- Linux I2C transfer API and V4L2 subdevice/tuner/video definitions.
- V4L2 analog standard masks for PAL B/G, PAL I, PAL D/K, and SECAM L.
- Optional compile-time `MPX_DEBUG` block for readback diagnostics.

## Integration Points

- Registers as I2C driver `sony-btf-mpx` with ID `sony-btf-mpx`.
- Intended to be attached by an analog TV capture bridge that broadcasts standard and tuner mode changes.
- Exposes tuner ops for `g_tuner`/`s_tuner` and video op `s_std`.
- The module parameter `force_mpx_mode` exists but is not used in the displayed code.

## Risks

- `mpx_setup()` increments `mode` for any non-mono requested audio mode; the table layout must remain exactly paired for this to be safe.
- There is no bounds check after mode increment, so a future table or standard mapping change could overrun `mpx_audio_modes`.
- I2C transfer return values are ignored in `mpx_write()` and reset writes, hiding hardware programming failures.
- `g_tuner()` reports all rx subchannels unconditionally rather than detected status.
- `force_mpx_mode` is declared as a module parameter but unused, which can mislead users and tests.

## Test/Build Signals

- Build should cover V4L2 tuner/video subdev ops and I2C transfer support.
- Probe tests should validate required adapter functionality, default state, and subdevice registration.
- Standard tests should map PAL B/G, PAL I, PAL D/K, SECAM L, and unrelated standards to the expected `mpxmode` behavior.
- Tuner tests should cover mono, stereo, LANG1, LANG2, invalid tuner type, and source high-byte selection for A2, NICAM, and L/L' NICAM.
- I2C tests should verify the reset sequence and ordered writes to MODUS, SOURCE, ACB, FM/NICAM/SCART prescale, SYSTEM, VOLUME, and A2 forced-mono register.

# Research: sources/linux/drivers/media/i2c/saa717x.c

## Purpose

`saa717x.c` is a reverse-engineered V4L2 I2C subdevice driver for Philips SAA717xHL audio/video decoder chips. It initializes a large captured register recipe, supports NTSC-oriented video decode/scaling, analog input routing, output streaming, tuner audio mode selection, audio routing, and user controls for picture and audio volume/tone/mute.

## Important APIs/Data Structures

- `struct saa717x_state` stores the subdevice, control handler, video standard/input/output/radio/playback flags, audio mode state, audio mixer values, and selected audio input.
- `saa717x_write()` and `saa717x_read()` implement 16-bit register-address I2C transfers, including special 3-byte firmware/audio registers.
- `reg_init_initialize` is the main reverse-engineered initialization table; smaller tables configure tuner, composite, and S-Video input behavior.
- `reg_set_audio_template` maps mono/stereo/language selections to digital output selection register values.
- `get_inf_dev_status()` reads decoder audio status from register `0x528` and derives dual/stereo flags.
- Scaling helpers `set_h_prescale()` and `set_v_scale()` program task A/B scaler registers used by `saa717x_set_fmt()`.

## Control Flow

Probe requires SMBus byte-data functionality, allocates state, initializes the V4L2 subdevice, writes a four-register sequence to select/read chip ID, accepts known IDs for SAA7171/7173/7174A/7174HL, creates picture and audio controls, initializes default NTSC/audio state, writes the large initialization table, applies control defaults, and waits two seconds for the chip to settle.

Video routing accepts input modes 0 through 9 except reserved mode 5. The high bit of the input argument marks tuner input. The function updates the input mux register, bypasses the chroma trap for S-Video modes, applies tuner or forced-stereo audio output mapping, and writes the appropriate input-specific setup table.

Format setting accepts only pad 0 and `MEDIA_BUS_FMT_FIXED`, bounds width to 1..1440 and height to 1..960, marks output as interlaced SMPTE 170M, and on active formats computes prescale, horizontal scale, and vertical scale from fixed NTSC 704x480 source constants. It programs both task A and task B output sizes.

Audio controls cache V4L2 values and call `set_audio_regs()` to compute left/right dB values from volume and balance, write mute/volume, bass/treble, and selected audio input. Tuner ops expose detected mono/stereo/dual status and allow requested mono/stereo/LANG1/LANG2 modes.

Remove unregisters the subdevice and frees controls.

## Dependencies

- Linux I2C transfers, scheduler timeout state, and V4L2 subdevice/control APIs.
- V4L2 tuner, audio routing, pad format, and advanced debug definitions.
- Hardware knowledge encoded in reverse-engineered register tables rather than a public per-register abstraction.

## Integration Points

- Registers as I2C driver `saa717x` with ID `saa717x`.
- Exposes core log/debug ops, tuner ops, audio routing, video routing/standard/stream ops, and pad format setting.
- Intended for older analog capture bridges that can route tuner/composite/S-Video inputs and consume fixed media-bus decoder output.
- Uses V4L2 audio controls directly on the decoder subdevice.

## Risks

- The file explicitly says the driver is reverse engineered and currently only working for NTSC; PAL/SECAM standard selection is effectively not implemented.
- `saa717x_write()` returns boolean success rather than negative errno, which can obscure I2C failure propagation.
- The initialization table is very large, repetitive, and undocumented in places; changing it is high risk without hardware and bus traces.
- Format scaling uses fixed NTSC dimensions and only loose bounds, so non-NTSC or unusual sizes may produce bad scaler programming.
- Probe sleeps for two seconds, which can slow device enumeration.
- Several fields such as playback/audio are marked FIXME or initialized without full use in the displayed code.

## Test/Build Signals

- Build should cover V4L2 controls, tuner/audio/video/pad ops, and optional advanced debug support.
- Probe tests should validate adapter functionality, chip-ID accept/reject behavior, control creation, and init-table write coverage.
- Routing tests should exercise valid tuner/composite/S-Video modes, rejection of input 5 and above 9, chroma trap toggling, and audio mode table writes.
- Format tests should verify pad/code rejection, TRY format no hardware writes, scaler values for representative NTSC sizes, and bounds errors.
- Audio tests should cover mute, volume, balance, bass, treble, audio input range, tuner audio mode requests, and rxsubchans derived from status register bits.

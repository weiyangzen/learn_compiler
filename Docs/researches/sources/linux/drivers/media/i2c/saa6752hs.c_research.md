# Research: sources/linux/drivers/media/i2c/saa6752hs.c

## Purpose

`saa6752hs.c` is a V4L2 I2C subdevice driver for the Philips SAA6752HS MPEG-2 encoder. It programs MPEG transport stream parameters, audio/video encoding controls, frame-size-dependent encoder mode, PAT/PMT tables, bitrates, and analog video standard selection.

## Important APIs/Data Structures

- `enum saa6752hs_videoformat` maps supported encoder picture sizes: D1, 2/3 D1, 1/2 D1, SIF, and unknown.
- `struct saa6752hs_mpeg_params` stores transport-stream PIDs, audio encoding/bitrate, video aspect, bitrate mode, target bitrate, and peak bitrate.
- `struct saa6752hs_state` holds the V4L2 subdevice, control handler, bitrate control cluster, chip revision, AC-3 capability, current MPEG parameters, video format, and TV standard.
- Static PAT, PMT, and AC-3 PMT templates are patched at initialization and CRC32 recalculated before writing to the chip.
- `saa6752hs_chip_command()` sends reset/start/stop/reconfigure commands and polls status bit `0x20` until the chip is idle or times out.
- V4L2 controls expose MPEG audio/video/stream parameters and update `state->params`.

## Control Flow

Probe initializes the V4L2 I2C subdevice, reads revision data from register `0x13`, enables AC-3 controls for revision `0x0206`, installs MPEG controls, clusters video bitrate mode/target/peak controls, applies default control values, and defaults to 625-line input.

The `.init` core op performs the hardware programming sequence. It writes the selected video format and input-line count first because the video-format write resets other settings. It then programs bitrate, GOP, quantizer range, TS output protocol, leading null bytes, and recomputed PAT/PMT tables using the selected PIDs and audio encoding. Finally it starts the encoder and patches the MPEG sequence header aspect-ratio bit by reading and rewriting a private register window.

Pad format negotiation accepts only pad 0 and `MEDIA_BUS_FMT_FIXED`, rounds requested width/height to the nearest supported encoder size, reports interlaced SMPTE 170M format, and stores the active video-format enum for later init. `s_std()` records whether the upstream analog input is 525/60 or 625/50.

Control writes update the cached MPEG parameters. The bitrate-mode control also activates/deactivates peak bitrate and copies clustered bitrate values from bits per second to kilobits per second for register programming.

## Dependencies

- Linux I2C byte transfers, delays, timers/jiffies, and CRC32 helpers.
- V4L2 subdevice, pad, common MPEG control, and control-handler APIs.
- Media-bus fixed-format definitions and analog standard definitions.

## Integration Points

- Registers as I2C driver `saa6752hs` with ID `saa6752hs`.
- Bridges call `.init` to configure and start the encoder after setting format, standard, controls, and leading null bytes.
- Exposes MPEG controls for stream type, PIDs, audio encoding/bitrate/sample frequency, video encoding/aspect/bitrate mode, bitrate, and peak bitrate.
- Produces MPEG-2 transport stream output with PAT/PMT contents matching configured PIDs.

## Risks

- Many I2C writes use helper wrappers that ignore transfer return values, so partial hardware programming can be missed.
- Control defaults for audio/video PID labels differ between `param_defaults` and control construction: audio and video PID defaults appear swapped in the probe control defaults relative to the parameter struct.
- Format handling always uses PAL-style heights in the table and has a FIXME for NTSC dimensions, so 525-line configurations may rely on chip behavior rather than precise pad dimensions.
- The aspect-ratio patch sequence uses magic register writes and assumes the readback window layout.
- `.init` starts the encoder unconditionally and does not propagate errors from all intermediate I2C operations.

## Test/Build Signals

- Build should cover MPEG V4L2 controls, CRC32, pad operations, and I2C subdevice support.
- Probe tests should exercise revision detection with and without AC-3 support, control creation errors, bitrate cluster setup, and default parameter state.
- Format tests should verify rounding to 720, 480, 352x576, and 352x288, rejection of nonzero pads, and TRY format not changing active state.
- Init tests should verify PAT/PMT PID substitution, CRC recomputation, AC-3 PMT selection, bitrate register programming for CBR/VBR and 256/384 kbit audio, standard-dependent line count, command timeout handling, and aspect bit updates.

# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-radio-common.c

## Purpose
`vivid-radio-common.c` contains radio RX/TX shared frequency-band, frequency-setting, signal-quality, and RDS-generator initialization logic.

## Important APIs/Data Structures
It exports `vivid_radio_bands`, `vivid_radio_rds_init()`, `vivid_radio_g_frequency()`, and `vivid_radio_s_frequency()`. Key structures are `struct v4l2_frequency_band`, `struct v4l2_frequency`, `struct vivid_rds_gen`, and radio state in `struct vivid_dev`.

## Control Flow
Frequency setting validates tuner zero, chooses AM/SW/FM band by threshold, clamps the requested frequency into that band, stores it, recalculates signal quality, and refreshes RDS data. RDS initialization either copies TX control values for loopback, leaves data to block I/O, or fills default generated RDS/RBDS data, then optionally mirrors RDS fields into RX controls before generating the block array.

## Dependencies
The file depends on vivid core, control seek-mode definitions, radio range definitions, and the RDS generator. It uses V4L2 tuner/frequency UAPI constants and string/control helper APIs.

## Integration Points
Radio RX and TX handlers call the frequency helpers. Radio controls in `vivid-ctrls.c` mutate fields read here. RDS read/write paths consume or populate `dev->rds_gen.data`.

## Risks
Signal quality and loopback selection depend on both RX and TX frequency state, so changing frequency in either direction has cross-device effects. RDS control locking is centered on `radio_tx_rds_pi`, assuming the clustered controls are protected together. Band threshold logic must stay aligned with published ranges.

## Test/Build Signals
Build signals include missing radio constants and RDS generator APIs. Runtime checks include `VIDIOC_G/S_FREQUENCY`, band clamping, RDS loopback when TX frequency matches RX, and RX RDS controls updating from TX/default data.

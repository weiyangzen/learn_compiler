# Research: sources/linux/drivers/media/radio/radio-trust.c

## Purpose
`radio-trust.c` supports the Trust FM Radio ISA card using the shared `radio-isa` framework. It programs tuner and audio chips over a bit-banged two-wire bus implemented with ISA port bits.

## Important APIs/Data Structures
`struct trust` embeds `struct radio_isa_card` and an `ioval` latch. `write_i2c()` emits start/data/ack/stop sequences using SCL/SDA bit macros. The card uses `TDA7318_ADDR` for audio controls and `TSA6060T_ADDR` for tuner programming. Custom controls add bass and treble through `trust_s_ctrl()`.

## Control Flow
Module init registers the ISA driver for up to two cards. The common framework probes configured or known ports. `trust_initialize()` sets default audio attenuation and input gain, then creates bass/treble controls. Frequency setting converts to 10 kHz units, adds 10.7 MHz IF, and writes a multi-byte PLL sequence. Mute/volume and stereo update latch bits and write audio control values.

## Dependencies
This file depends on `radio-isa`, port I/O, V4L2 controls through the framework, varargs for the I2C helper, and module parameter arrays.

## Integration Points
The driver supplies hardware-specific callbacks to `radio-isa`; the framework owns device registration and common V4L2 operations. It supports ports `0x350` and `0x358`, stereo, and volume up to 31.

## Risks
The bit-banged I2C does not inspect ACK results; it only clocks an acknowledge bit. Signal reporting ORs 100 reads and treats any bit set as no signal. Audio controls depend on a custom nonlinear bass/treble mapping table.

## Test/Build Signals
Build requires the radio ISA framework. Runtime checks include successful probe at allowed ports, initialized TDA7318 defaults, working mute/volume/stereo/bass/treble, PLL tuning, signal status, and clean ISA unregister.

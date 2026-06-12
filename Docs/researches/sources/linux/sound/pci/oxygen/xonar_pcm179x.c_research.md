# Research: sources/linux/sound/pci/oxygen/xonar_pcm179x.c

## Purpose
This file implements Xonar models based on PCM1796/PCM1792A DACs, including D2/D2X, HDAV1.3 variants, Essence ST/STX/STX II, and Xense. It handles codec programming, CS2000 clocking, HDMI integration, GPIO output routing, mixer controls, and model dispatch.

## Important APIs/Data Structures
`struct xonar_pcm179x` embeds generic Xonar state and tracks DAC count, PCM1796 shadows, current rate, H6 daughterboard state, headphone gain, CS2000 state, and broken-I2C mode. `struct xonar_hdav` extends it with HDMI state. Key model objects are `model_xonar_d2`, `model_xonar_hdav`, and `model_xonar_st`; public dispatch is `get_xonar_pcm179x_model()`.

## Control Flow
Model dispatch switches on subsystem ID and may read daughterboard GPIOs to adjust channel counts and callbacks. Init paths select SPI or I2C, seed DAC shadows, configure GPIOs, initialize CS53x1 and optional CS2000/HDMI, then enable outputs after anti-pop delay. PCM parameter callbacks update PCM1796 oversampling/de-emphasis and, for ST/Xense, adjust CS2000 and Oxygen MCLK settings. Mixer callbacks update rolloff, de-emphasis, analog loopback, HDMI switch, ST/Xense output selection, and headphone gain offsets.

## Dependencies
The file depends on `xonar.h`, `cm9780.h`, `pcm1796.h`, `cs2000.h`, common Oxygen SPI/I2C/GPIO/AC'97 helpers, Xonar HDMI helpers, and ALSA control/PCM/TLV APIs.

## Integration Points
It integrates through `virtuoso.c` model dispatch and through `struct oxygen_model` callbacks consumed by the common PCM, mixer, PM, UART, and proc paths.

## Risks
The snapshot contains duplicated lines in `pcm1796_write()`, `update_pcm1796_deemph()`, and `xense_output_switch_put()`, likely causing build or logic issues. Hardware variants share dense GPIO definitions; wrong daughterboard detection or broken-I2C handling can expose invalid controls or mute DACs. CS2000 rate programming must align with Oxygen I2S MCLK.

## Test/Build Signals
Build signal is successful `snd-virtuoso` compilation. Runtime signals include correct Xonar model names, working D2/ST/HDAV/Xense controls, valid H6 channel exposure, HDMI command updates, clean rate switching, and useful PCM1796/CS2000 register dumps.

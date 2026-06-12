# Research: sources/linux/sound/pci/oxygen/xonar_hdmi.c

## Purpose
This file implements helper support for HDMI-equipped Xonar HDAV models by sending command packets over the Oxygen MPU401/UART interface and constraining HDMI PCM capabilities.

## Important APIs/Data Structures
Public helpers are `xonar_hdmi_init()`, `xonar_hdmi_cleanup()`, `xonar_hdmi_resume()`, `xonar_hdmi_pcm_hardware_filter()`, `xonar_set_hdmi_params()`, and `xonar_hdmi_uart_input()`. `struct xonar_hdmi` stores the five command parameters sent with command `0x54`.

## Control Flow
Initialization resets UART, sends setup commands, and pushes default HDMI parameters. Parameter changes encode IEC958 sample-rate status, channel-pair count, sample format width, and an enable-like parameter before sending an update command. Cleanup sends a disable command. UART input accumulates bytes in the common Oxygen buffer and logs messages ending in `OK`.

## Dependencies
It depends on Oxygen UART helpers, ALSA PCM parameter helpers, IEC958 constants from `asoundef.h`, and Xonar model state.

## Integration Points
`xonar_pcm179x.c` uses these helpers for HDAV models via model callbacks: init, cleanup, resume, hardware filter, DAC parameter updates, and UART input.

## Risks
The packet protocol is manually encoded with a simple checksum and sparse documentation. Unsupported rates are filtered for HDMI playback, but a missed path could send invalid parameters. UART buffer handling is shared with interrupt code.

## Test/Build Signals
Build signal is successful `snd-virtuoso` compilation. Runtime signals include HDMI command acknowledgements in debug logs, constrained HDMI PCM rates, and HDMI audio updating correctly on rate/channel/format changes.

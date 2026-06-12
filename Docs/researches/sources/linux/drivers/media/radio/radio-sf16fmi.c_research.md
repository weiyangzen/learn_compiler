# Research: sources/linux/drivers/media/radio/radio-sf16fmi.c

## Purpose
`radio-sf16fmi.c` drives SF16-FMI, SF16-FMP, and SF16-FMD ISA/ISAPnP FM radio cards. It directly registers a V4L2 radio device and uses the LM7000 helper for tuner serial programming.

## Important APIs/Data Structures
`struct fmi` stores V4L2 state, control handler, video device, I/O base, mute state, current frequency, and mutex. `fmi_set_pins()` adapts LM7000 pin callbacks to card bits. V4L2 handlers expose tuner query, tuner set validation, frequency get/set, mute control, events, and control polling.

## Control Flow
Init probes ISAPnP first and then fixed ports `0x284` and `0x384` unless `io` is supplied. It claims the I/O region, registers V4L2, creates `V4L2_CID_AUDIO_MUTE`, sets default muted state and minimum frequency, programs LM7000, then registers the radio node. Frequency setting clamps to 87-108 MHz and rounds to 800-unit steps before `lm7000_set_freq()`. Signal strength temporarily toggles the STRQ bit, sleeps, samples `io + 1`, and restores mute state.

## Dependencies
This file depends on V4L2 core/control/event helpers, ISA/ISAPnP APIs, port I/O, mutexes, sleeps, and the local `lm7000.h` helper.

## Integration Points
It integrates with ISAPnP for automatic port discovery, with V4L2 as a standalone radio device, and with LM7000 for tuner bit sequencing.

## Risks
PnP attachment and manual probing share global singleton state. Signal measurement sleeps for 143 ms while holding the card mutex. The device has no hardware volume, only mute/unmute. Cleanup must detach PnP and release the region along every error path.

## Test/Build Signals
Build requires ISAPnP and V4L2. Runtime signals include PnP or fixed-port detection logs, successful region claim, correct mute bit behavior, stable LM7000 tuning, plausible signal reads, and clean release of I/O/PnP resources on unload.

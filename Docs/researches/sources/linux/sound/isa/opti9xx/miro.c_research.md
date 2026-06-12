# Research: sources/linux/sound/isa/opti9xx/miro.c

## Purpose
`miro.c` is the ALSA driver for Miro miroSOUND PCM1 pro, PCM12, and PCM20 Radio cards. It combines OPTi9xx codec configuration with Miro ACI control, custom mixer controls, proc reporting, WSS PCM/timer, optional MPU-401, and optional OPL4 synthesis.

## Important APIs/Data Structures
`struct snd_miro` holds OPTi hardware identity, mixer-controller resources, WSS/MPU/DMA resources, card pointer, and `struct snd_miro_aci *aci`. The global `aci_device` stores ACI state exported via `snd_aci_get_aci()`, while `snd_aci_cmd()` is exported as the serialized ACI command interface. Important local flows include ACI busy/read/write helpers, mixer callbacks for volume/EQ/preamp/amp/capture, `snd_miro_init()`, OPTi register read/write/configure/check routines, ACI detection, common probe, ISA probe, and PnP probe.

## Control Flow
ISA probe allocates a card, detects an OPTi 82C929 or 82C924 controller, finds free WSS/MPU/IRQ/DMA resources if needed, then calls `snd_miro_probe()`. PnP probe activates audio, MPU, and MC devices, extracts resources, initializes as OPTi924, validates the controller, and enters the same common probe. Common probe requests MC resources, detects and initializes the ACI chip, creates `/proc` info, configures OPTi registers for WSS/OPL4/MPU, creates WSS PCM/mixer/timer, adds Miro ACI mixer controls based on product ID, names the card from ACI vendor/product, optionally creates MPU and OPL4 devices, applies ACI defaults, and registers the ALSA card.

## Dependencies
The driver depends on Linux ISA, PnP, I/O, DMA helper, and ALSA WSS, MPU-401, OPL4, control, info/proc, initval, and ACI header APIs. It uses legacy free-resource helpers for non-PnP ISA detection.

## Integration Points
The WSS codec supplies PCM, mixer, and timer. Miro ACI supplies board-specific mixer, EQ, radio, preamp, line boost, solo/capture, WSS, and IDE controls. OPL4 integration probes FM/wavetable at the configured FM port. The exported ACI APIs can be consumed by other ALSA code needing Miro ACI access.

## Risks
The file has several duplicated lines in the captured source, including duplicate local declaration in `snd_miro_get_capture()`, repeated `.get` initializer, and repeated WSS base assignment; these would be compiler-sensitive. ACI operations can sleep in busy waits and must stay mutex-serialized. PnP and ISA paths use global module parameters and a single-probe flag, limiting multiple cards. Suspend/resume is explicitly marked FIXME for ISA.

## Test/Build Signals
Build signals include successful compilation with optional `CONFIG_PNP`. Runtime signals include detection of OPTi chip and ACI vendor/product/version, successful WSS PCM creation, `/proc` entry named `miro`, mixer controls matching PCM1/PCM12/PCM20 capabilities, and optional MPU/OPL4 probe logs.

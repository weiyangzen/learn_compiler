# Research: sources/linux/sound/isa/opl3sa2.c

## Purpose
`opl3sa2.c` is the ALSA driver for Yamaha OPL3-SA2/SA3 class ISA sound cards. It detects and configures the control port, creates WSS PCM/mixer/timer devices, optional OPL3 FM and MPU-401 MIDI devices, exposes chip-specific mixer controls, handles shared interrupts, and supports ISA/PnP registration plus suspend/resume.

## Important APIs/Data Structures
The central state is `struct snd_opl3sa2`, containing chip version, control port resource, IRQ, DMA mode, register cache, WSS codec pointer, optional synth/rawmidi objects, and cached master mixer controls. Important functions include register accessors, `snd_opl3sa2_detect()`, `snd_opl3sa2_interrupt()`, mixer get/put callbacks, `snd_opl3sa2_mixer()`, PnP resource extraction, card allocation, card probe, ISA/PnP probe callbacks, and module init/exit.

## Control Flow
ISA probe validates module parameters unless PnP is enabled. PnP probe activates a PnP device and fills `sb_port`, `wss_port`, `fm_port`, `midi_port`, `port`, DMA, and IRQ arrays. Common probe sets chip parameters, detects the Yamaha control registers by write/read tests, configures power, IRQ, DMA, and speaker mode, requests the IRQ, creates the WSS codec at `wss_port + 4`, registers PCM/mixer/timer, adds OPL3-SA mixer controls, optionally creates OPL3 hwdep and MPU-401 rawmidi, formats the card long name, and registers the card. The interrupt handler demultiplexes OPL3, MPU, WSS, and hardware volume events from `OPL3SA2_IRQ_STATUS`.

## Dependencies
It depends on Linux ISA, PnP, PM, I/O port, and interrupt APIs, and ALSA WSS, MPU-401, OPL3, control, TLV, and initval APIs. It uses PnP IDs for Yamaha and NeoMagic-compatible devices.

## Integration Points
WSS integration provides PCM, mixer, and timer. OPL3 integration provides FM timers and hwdep. MPU-401 integration provides MIDI. Mixer integration renames WSS AUX controls to CD/FM and adds OPL3-SA master, mic, ZV, and SA3 tone/3D controls. Module init registers ISA, PnP BIOS, and PnP card drivers when enabled.

## Risks
Resource arrays are per-card, and PnP/ISA paths share static indexes. Mixer register writes depend on `ctlregs` cache consistency. Hardware volume interrupts notify cached master controls only if both control pointers are present. There is a duplicated `return err;` inside the SA3 tone-control loop, unreachable but suspicious. ISA mode requires explicit ports and can fail early if any are left auto.

## Test/Build Signals
Build signals vary with `CONFIG_PNP` and `CONFIG_PM`. Runtime signals include successful detection of control registers, creation of WSS PCM at `wss_port + 4`, OPL3 and MPU devices when ports are valid, mixer control rename success, and correct suspend/resume register restoration.

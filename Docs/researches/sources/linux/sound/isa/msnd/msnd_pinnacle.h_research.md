# Research: sources/linux/sound/isa/msnd/msnd_pinnacle.h

## Purpose
`msnd_pinnacle.h` defines the Pinnacle/Fiji-specific constants consumed by the shared MSND board implementation and mixer. It covers logical-device configuration registers, DSP host-port layout, interrupt/status IDs, queue sizes, MIDI patching, SMA offsets, firmware names, and card long name.

## Important APIs/Data Structures
The file is macro-only. Important groups include Pinnacle logical configuration registers (`IREG_LOGDEVICE`, `IREG_IO0_BASEHI`, `IREG_IRQ_NUMBER`, `IREG_MEMBASEHI`, activation bits), DSP reset/block selectors, DSP status message IDs, queue constants (`DAR_BUFF_SIZE`, `MIDQ_BUFF_SIZE`, `DSPQ_BUFF_SIZE`, `DSPQ_DATA_BUFF`), MIDI input/output selectors, and the Pinnacle/Fiji SMA field map including playback/capture formats, mixer pots, peaks, DAT status, and DSP play count.

## Control Flow
No functions are defined, but the constants drive `msnd_pinnacle.c` control flow. Non-PnP configuration writes the `IREG_*` registers. DSP reset uses `HP_DSPR`, queue initialization uses `DSPQ_DATA_BUFF`, and firmware upload uses `pndspini.bin` and `pndsperm.bin`. Mixer code writes the `SMA_*` fields and sends `HDEXAR_*` auxiliary commands.

## Dependencies
It depends on `msnd.h` for shared command IDs and helper conversion macros. `msnd_pinnacle_mixer.c` includes it directly because it needs Pinnacle SMA mixer offsets and auxiliary request values.

## Integration Points
`msnd_pinnacle.c` includes this header for the normal Pinnacle build. The `LONGNAME`, `INITCODEFILE`, and `PERMCODEFILE` macros feed module metadata and firmware loading.

## Risks
Logical-device programming constants can alter card hardware configuration, including IDE and joystick functions. The SMA offsets are tightly coupled to the firmware loaded into the DSP. Digital daughterboard support depends on both `F_HAVEDIGITAL` and the `SMA_wCurrDAT*`/auxiliary command definitions being correct.

## Test/Build Signals
Successful build of the Pinnacle module validates macro availability. Runtime signals include successful PnP or config-port setup, firmware load from the named files, DSP queue operation using `DSPQ_DATA_BUFF`, and mixer controls updating SMA fields without DSP auxiliary-command errors.

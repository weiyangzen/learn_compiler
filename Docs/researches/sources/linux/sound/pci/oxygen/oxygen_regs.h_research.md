# Research: sources/linux/sound/pci/oxygen/oxygen_regs.h

## Purpose
This header defines the C-Media Oxygen hardware register map and bit fields used by all common and model-specific driver code.

## Important APIs/Data Structures
The macro set covers DMA address/count/interrupt counters for six channels, DMA status/pause/reset/flush, interrupt masks/status, misc/function controls, record/play formats, I2S format registers, S/PDIF control/status bits, EEPROM, two-wire/I2C, SPI, MPU401, GPI/GPIO, MCU two-wire, playback routing, record routing, ADC monitor, AC'97 control and slot configuration, and revision/package ID fields.

## Control Flow
There is no executable flow. Runtime code composes these macros in read/modify/write operations through `oxygen_io.c` helpers.

## Dependencies
All files that touch hardware registers depend on this header, directly or through `oxygen.h`. The meanings of fields are tied to the Oxygen/CMI878x hardware specification.

## Integration Points
This header is the shared contract between low-level I/O, common probe/init, PCM DMA setup, mixer routing, interrupt handling, AC'97 helpers, and board GPIO logic.

## Risks
A wrong register offset or mask affects every model using that path. Because many constants are bit fields in shared registers, incorrect masks can clobber unrelated hardware state. The header has no compile-time validation against hardware documentation.

## Test/Build Signals
Build signals are successful compilation of all directory objects. Runtime signals include correct register dumps, stable interrupt behavior, DMA operation on all enabled PCMs, and working GPIO/SPI/I2C/AC'97 transactions.

# Research: sources/linux/sound/soc/mediatek/mt2701/mt2701-reg.h

## Purpose
This header defines MT2701 AFE register offsets and bit masks used by the MT2701 clock and PCM platform drivers.

## Important APIs/Data Structures
- Register offsets cover audio top control, DAIBT/MRGIF, ASYS timing, I2S in/out, connection matrix, IRQs, DAC control, memif base/current pointers, and DAI buffers.
- Bit definitions include DAIBT enable/ready/wide/MRG bits, MRG interface mode/enables, ASYS timing enable, ASRC init values, AFE on, DLM buffer format fields, and I2S FS/reset/enable/mode fields.
- Helper macros such as `ASYS_I2S_CON_FS_SET(x)` and `AFE_MEMIF_PBUF_SIZE_DLM_CH(x)` compose register values.

## Control Flow
The header has no control flow. Its constants are consumed by regmap operations in clock enable/disable, I2S prepare/shutdown, BT MRG setup, DLM memif configuration, DAPM mixer definitions, and memif/IRQ metadata.

## Dependencies
It is included by `mt2701-afe-common.h` and indirectly by MT2701 implementation files. The macros assume 32-bit MMIO register access through regmap.

## Integration Points
This file is the hardware register contract for `mt2701-afe-clock-ctrl.c` and `mt2701-afe-pcm.c`. DAPM route controls also use connection register offsets and bit positions from this header.

## Risks
Incorrect offsets or masks directly misprogram hardware. Some constants are used as array metadata and DAPM control bit positions, so subtle bit drift can break audio routing without compile-time failure.

## Test/Build Signals
Compilation verifies symbol availability. Runtime signals are correct clock gating, I2S FS programming, BT MRG operation, DLM interleaving, and IRQ/memif behavior on MT2701 hardware.

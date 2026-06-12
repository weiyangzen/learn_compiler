# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v6.h

## Purpose
`regs-mfc-v6.h` defines the MFC v6 hardware interface: host/RISC command registers, common instance registers, decoder and encoder register blocks, codec IDs, alignment constraints, scratch-buffer formulas, context sizes, firmware size, CPB size, and version identity.

## Important APIs/Data Structures
Important macros include v6 command/status offsets (`S5P_FIMV_HOST2RISC_CMD_V6`, `S5P_FIMV_RISC2HOST_CMD_V6`), command IDs (`S5P_FIMV_H2R_CMD_*_V6`, `S5P_FIMV_R2H_CMD_*_V6`), common registers (`S5P_FIMV_INSTANCE_ID_V6`, `S5P_FIMV_CODEC_TYPE_V6`, context memory registers), decoder buffer/status registers (`S5P_FIMV_D_*_V6`), encoder configuration registers (`S5P_FIMV_E_*_V6`), v6 codec IDs, alignment macros, and `S5P_FIMV_SCRATCH_BUF_SIZE_*_V6()` formulas.

## Control Flow
There is no executable flow. The runtime flow is external: `s5p_mfc_cmd_v6.c` writes these command and context registers, `s5p_mfc_ctrl.c` resets and initializes v6-plus hardware using these offsets, and operation code reads frame/status/output registers during decode/encode.

## Dependencies
The header depends on `<linux/kernel.h>` and `<linux/sizes.h>`. It is included indirectly by higher generation headers and by common MFC code through the register include chain.

## Integration Points
It is the base for v6-plus hardware, and later `regs-mfc-v7.h`, `regs-mfc-v8.h`, `regs-mfc-v10.h`, and `regs-mfc-v12.h` layer on it. It integrates with command selection in `s5p_mfc_cmd.c`, v6 command programming in `s5p_mfc_cmd_v6.c`, and v6-plus checks such as `IS_MFCV6_PLUS(dev)`.

## Risks
This header encodes many DMA sizes and offsets; wrong values can lead to memory corruption, firmware command failures, or incorrect V4L2 frame metadata. Some codec gaps are marked as FIXME, so not every firmware codec value is represented. Register-clear count and address ranges are used during reset, making mistakes especially destructive.

## Test/Build Signals
Compilation of v6-plus command/operation code validates symbol coverage. Runtime signals include successful `s5p-mfc-v6.fw` or `s5p-mfc-v6-v2.fw` initialization, open-instance completion, sequence parsing, buffer initialization, frame-done interrupts, and no watchdog resets under decode/encode workloads.

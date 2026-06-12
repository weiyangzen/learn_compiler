# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v6.c

## Purpose
`s5p_mfc_cmd_v6.c` implements the command protocol used by MFC v6 and later hardware generations. It programs v6-style command, context, codec, and interrupt registers instead of the v5 argument-register protocol.

## Important APIs/Data Structures
The core helper is `s5p_mfc_cmd_host2risc_v6()`, which clears `S5P_FIMV_RISC2HOST_CMD_V6`, writes `S5P_FIMV_HOST2RISC_CMD_V6`, and raises `S5P_FIMV_HOST2RISC_INT_V6`. The sys-init callback allocates the device context buffer and writes `S5P_FIMV_CONTEXT_MEM_ADDR_V6` and `S5P_FIMV_CONTEXT_MEM_SIZE_V6`. Open-instance maps `ctx->codec_mode` to v6-plus firmware codec IDs, writes codec type, context address/size, disables CRC, and issues open-instance. Close-instance writes `S5P_FIMV_INSTANCE_ID_V6` and issues close-instance. `s5p_mfc_cmd_host2risc_v6_args()` adapts the v6 helper to the generic vtable signature.

## Control Flow
System init first allocates common context memory via hardware ops, then sends SYS_INIT. Open-instance selects the codec ID, sets `dev->curr_ctx`, programs context memory, and issues OPEN_INSTANCE. Sleep/wakeup issue direct commands. Close-instance refuses already-free contexts and otherwise sends CLOSE_INSTANCE for the current instance.

## Dependencies
The file depends on `s5p_mfc_common.h`, `s5p_mfc_cmd.h`, `s5p_mfc_debug.h`, `s5p_mfc_intr.h`, `s5p_mfc_opr.h`, and v6 register definitions reachable through common headers. It requires operation callbacks for device context buffer allocation.

## Integration Points
It is selected for v6, v7, v8, v10, and v12 by `s5p_mfc_cmd.c`. It integrates with firmware init/sleep/wakeup in `s5p_mfc_ctrl.c`, instance lifecycle in `s5p_mfc_ctrl.c`, codec format selection in decode/encode code, and version-specific operation callbacks.

## Risks
All later hardware generations share this backend; codec mappings for HEVC, VP9, VP8 encode, and HEVC encode must match the actual firmware variant. The generic `cmd_host2risc` arguments are ignored on v6-plus, so callers needing register arguments must program registers directly before issuing commands. Missing context-buffer allocation support makes SYS_INIT fail before command issue.

## Test/Build Signals
Runtime signals are successful firmware status, SYS_INIT, OPEN_INSTANCE, and CLOSE_INSTANCE returns on v6-plus devices; correct codec acceptance for H264/MPEG/VP8/HEVC/VP9; and no stuck host/RISC interrupt path.

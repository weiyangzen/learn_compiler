# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-command.h

## Purpose
This header defines the mailbox command protocol between the host CPU and the FIMC-IS firmware running on the ISP-side CPU.

## Important APIs/data structures
Important definitions include `FIMC_IS_COMMAND_VER`, host-to-IS commands (`HIC_PREVIEW_STILL`, `HIC_STREAM_ON`, `HIC_SET_PARAMETER`, `HIC_OPEN_SENSOR`, `HIC_GET_SET_FILE_ADDR`, and others), IS-to-host commands (`IHC_GET_SENSOR_NUM`, `IHC_SET_FACE_MARK`, `IHC_FRAME_DONE`, `IHC_AA_DONE`, `IHC_NOT_READY`), and reply commands (`IH_REPLY_DONE`, `IH_REPLY_NOT_DONE`). It also defines scenario enums and packed register-layout structures `is_common_regs` and `is_mcuctl_reg`.

## Control flow
There is no executable flow, but the intended protocol is clear: host writes an HIC command and arguments to shared registers, raises an MCUCTL interrupt, then waits for an IHC or reply command from firmware. Firmware replies use parameter registers described by `is_common_regs`.

## Dependencies
The header depends only on integer types available to the including translation unit. It is included by FIMC-IS core, register, and parameter code.

## Integration points
`fimc-is.c` decodes firmware commands and replies using these constants. `fimc-is-regs.c` writes HIC commands into `MCUCTL_REG_ISSR()` mailboxes. Scenario IDs index `struct fimc_is::config[]`.

## Risks
The command values must match the firmware binary. Changing or misusing a value can deadlock initialization or stream control. The packed register structures document layout but the active code mostly uses explicit ISSR offsets, so duplicated layout knowledge must stay consistent.

## Test/build signals
Build signals are constant references from FIMC-IS source files. Runtime signals include successful firmware boot reply, sensor open reply, setfile address/load replies, mode-change replies, and stream-on/off replies with the expected command IDs.

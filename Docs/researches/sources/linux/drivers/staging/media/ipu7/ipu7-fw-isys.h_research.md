# Research: sources/linux/drivers/staging/media/ipu7/ipu7-fw-isys.h

## Purpose
Declares the IPU7 ISYS firmware control API and debug dump helpers.

## Important APIs/Data Structures
Includes ISYS ABI structures and forward-declares `device`, `ipu7_insys_buffset`, `ipu7_insys_stream_cfg`, and `ipu7_isys`. Functions cover firmware init/release/open/close, simple/complex command sending, response token get/put, and stream/buffer dump helpers.

## Control Flow
No implementation flow is present. Callers initialize firmware once, open it before commands, send typed stream commands, process responses, and close/release at teardown.

## Dependencies
Includes Linux types and `abi/ipu7_fw_isys_abi.h`.

## Integration Points
Implemented by `ipu7-fw-isys.c` and used by ISYS stream/video/queue code to bridge V4L2 capture state into firmware syscom commands.

## Risks
The API exposes raw pointers and DMA addresses for command payloads; callers must ensure lifetime and cache coherency. Stream handles must correspond to configured syscom queues.

## Test/Build Signals
Compile/link validation occurs in ISYS module builds. Runtime signals include command submission and response handling without `-EBUSY` token failures.

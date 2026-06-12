# Research: sources/linux/drivers/misc/mei/mkhi.h

## Purpose
`mkhi.h` defines compact Management Kernel Host Interface message constants and packed message layouts used by MEI code that talks to Intel firmware. In this file set it is used by the late-binding and graphics-security paths to build or validate MKHI graphics messages.

## Important APIs/data structures
The file defines MKHI feature and command constants, including `MKHI_FEATURE_PTT`, firmware-capability command IDs, general firmware-version command IDs, and graphics group commands such as `MKHI_GFX_RESET_WARN_CMD_REQ` and `MKHI_GFX_MEMORY_READY_CMD_REQ`. `MKHI_GROUP_ID_GFX` identifies the graphics MKHI group. Data structures are packed wire formats: `struct mkhi_rule_id`, `struct mkhi_fwcaps`, `struct mkhi_msg_hdr`, `struct mkhi_msg`, and `struct mkhi_gfx_mem_ready`.

## Control flow
The header itself has no executable flow. Callers place a `struct mkhi_msg_hdr` at the beginning of request or response buffers, fill `group_id` and `command`, and interpret `result`. For graphics memory-ready messages, `struct mkhi_gfx_mem_ready` adds a 32-bit `flags` field that can carry `MKHI_GFX_MEM_READY_PXP_ALLOWED`.

## Dependencies
The header only depends on `<linux/types.h>`. It is intentionally small and packed so it can be included by MEI client drivers without pulling in the whole MEI core.

## Integration points
`mei_lb.c` includes this file to validate MKHI Late Binding v1 responses in the graphics group. Other MEI graphics/PXP paths can use the graphics reset-warning and memory-ready command IDs to coordinate GSC/PXP state with firmware.

## Risks
These definitions describe firmware ABI. Incorrect packing, endianness assumptions, or command IDs would cause silent protocol failures. The structures contain flexible arrays and must be sized by callers; the header provides no bounds checking.

## Test/build signals
Build signal is compile coverage of MEI clients including `mkhi.h`. Runtime validation is indirect: MKHI requests must receive responses with expected `group_id`, `command`, and `result` fields, and graphics/PXP firmware flows must accept the encoded structures.

# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc97b.h

## Purpose
`clc97b.h` defines NVC97B DMA push-buffer opcode encodings. It is a compact command packet format header, not a display state method header.

## Important APIs/data structures
The `NVC97B_DMA_*` macros define the packet fields: opcode bits 31:29, method count bits 27:18, method offset bits 15:2, data bits 31:0, jump offset bits 15:2, and subdevice mask bits 11:0. Opcode values cover incrementing method writes, jumps, non-incrementing method writes, and subdevice-mask changes. `NVC97B_DMA_DATA_NOP` is the zero no-op data value.

## Control flow
Control flow is encoded in the DMA stream format. Method opcodes advance through method offsets, non-incrementing methods repeatedly target the same offset, jump changes the command fetch offset, and set-subdevice-mask changes which subdevices receive subsequent commands.

## Dependencies
The header has no includes and is guarded by `_clc97b_h_`. It depends on host command submission code that knows how to pack these fields into 32-bit DMA words and on downstream class method headers that define the actual method offsets being targeted.

## Integration points
This file integrates with push-buffer builders, validators, and decoders for NVC97B-class channels. It provides the opcode-level envelope used to carry method writes from higher-level display or engine programming code.

## Risks
The method and jump offset fields use bits 15:2, wider than the NVC37B DMA encoding in this work item. Sharing encoders without accounting for that difference can truncate offsets or decode packets incorrectly. Bad jump offsets can make command processing read unintended memory. Incorrect method count values can desynchronize command parsing.

## Test/build signals
Build validation is limited to macro availability. Useful tests are packet encode/decode round trips for all opcodes, boundary tests for the 15:2 offset fields, NOP handling, subdevice-mask writes, and comparison against hardware command traces where available.

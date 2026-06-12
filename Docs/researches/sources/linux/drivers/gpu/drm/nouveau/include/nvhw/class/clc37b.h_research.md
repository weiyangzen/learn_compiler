# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc37b.h

## Purpose
`clc37b.h` defines NVC37B DMA push-buffer opcode encodings and a small display/window update interface. It is both a command packet format description and a method definition for point output updates.

## Important APIs/data structures
The `NVC37B_DMA_*` macros define DMA instruction fields: opcode bits 31:29, method count bits 27:18, method offset bits 13:2, data bits 31:0, jump offset bits 11:2, and subdevice mask bits 11:0. Supported opcodes are method, jump, non-incrementing method, and set-subdevice-mask. `NVC37B_DMA_DATA_NOP` defines a zero no-op payload.

The class methods are `NVC37B_UPDATE`, its `INTERLOCK_WITH_WINDOW` bit, and `NVC37B_SET_POINT_OUT(b)`, whose payload packs X and Y coordinates.

## Control flow
The DMA opcode fields define how a command stream advances: method opcodes write incrementing method offsets, non-incrementing methods repeatedly write one offset, jump changes the command fetch offset, and set-subdevice-mask changes target routing. Class-level flow is write point output state and then issue `UPDATE`, optionally interlocked with window state.

## Dependencies
There are no includes and the guard is `_clC37b_h_`. The file depends on host DMA command submission conventions and on display update/interlock semantics supplied by the hardware and surrounding driver code.

## Integration points
This header integrates with code that builds NVC37B command streams and with display code that programs point outputs. The DMA fields are especially relevant for push-buffer packet construction, validation, and debugging because they define how method offsets are encoded.

## Risks
Wrong DMA field packing can redirect commands, skip methods, or jump into invalid command memory. The method offset field is narrower than the related NVC97B header in this work item, so assuming a common offset width across classes would be unsafe. Misusing the window interlock bit can cause updates to latch out of phase with window state.

## Test/build signals
Build checks only macro syntax. Useful tests include command-stream decoding/encoding tests for all DMA opcodes, no-op handling, jump offsets, subdevice masks, and runtime point-output updates with and without window interlock.

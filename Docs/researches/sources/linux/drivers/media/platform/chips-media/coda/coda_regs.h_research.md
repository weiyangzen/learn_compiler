# Research: sources/linux/drivers/media/platform/chips-media/coda/coda_regs.h

## Purpose
`coda_regs.h` is the register map and bitfield contract for the CODA VPU driver. It names host-control, firmware-command, decoder, encoder, JPEG, product, GDI, and interrupt registers used by the CODA platform implementation, with per-generation differences for CODADX6, CODA7, and CODA9.

## Important APIs/data structures
This file has no functions or structs; its API is a set of preprocessor constants. Important groups include common control registers such as `CODA_REG_BIT_CODE_RUN`, `CODA_REG_BIT_BUSY`, `CODA_REG_BIT_RUN_COMMAND`, and `CODA_REG_BIT_INT_REASON`; command IDs such as `CODA_COMMAND_SEQ_INIT`, `CODA_COMMAND_PIC_RUN`, and `CODA_COMMAND_SET_FRAME_BUF`; codec mode IDs for CODADX6/CODA7/CODA9; decoder sequence, picture, and frame-buffer command/return registers; encoder sequence, picture, rate-control, slice, and header registers; JPEG bus/address registers; and CODA9 GDI/tiled-map helpers.

## Control flow
The control-flow model implied by the definitions is host driven: software loads firmware/work/parameter buffers, selects command index and codec standard, writes command-specific input registers, issues a `CODA_COMMAND_*` via `CODA_REG_BIT_RUN_COMMAND`, waits for busy/interrupt state, then reads command-specific return registers. Decoder flow uses sequence init, frame-buffer registration, picture run, display/decode index returns, and optional display flag control. Encoder flow uses sequence parameters, source addresses, bitstream buffer addresses, picture options, and return byte/count/status registers. JPEG commands have a separate family of registers for bitstream, MCU, Huffman/quant tables, restart intervals, and scaling.

## Dependencies
The header depends only on preprocessor usage, but semantic consumers depend on Linux MMIO helpers and the CODA driver data model outside this file. Several definitions encode hardware ABI details: endianness, AXI SRAM usage, tiled map type, codec mode numbers, success/error flags, and bit positions.

## Integration points
Driver code includes this header to avoid magic offsets when programming the CODA registers. It is an integration boundary between host-side V4L2/media logic, firmware commands, and hardware-specific register layouts. The mode and command constants also connect format negotiation decisions to firmware command values.

## Risks
The primary risk is register aliasing and generation variance: the same offset can mean different things for CODA7, CODA9, decoder, encoder, or JPEG paths. Bitfield constants are not type-checked, so wrong combinations can silently program invalid hardware state. Width/height packing and index macros rely on callers already validating alignment and hardware limits.

## Test/build signals
Build coverage comes from any CODA driver compilation that includes this header. Runtime signals are firmware command success bits, interrupt reasons, busy timeouts, and decoded/encoded stream behavior. Because the file is macro-only, static checks mainly catch spelling and include issues, while functional validation requires exercising supported CODA generations and codec paths.

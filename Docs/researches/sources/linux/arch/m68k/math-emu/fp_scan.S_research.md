# Research: sources/linux/arch/m68k/math-emu/fp_scan.S

## Purpose
This file is the main software FPU instruction scanner and dispatcher. It fetches trapped opcodes, decodes addressing modes and operand formats, materializes source operands in internal extended format, and dispatches to the appropriate move, arithmetic, or conditional handler.

## Important APIs/Data Structures
The exported entry points are `fp_scan` and the format-size table `fp_datasize`. Important internal assets include the large opcode dispatch table under `fp_getdest`, the ROM-constant table `fp_constants`, and helper labels for immediate decoding, data-register sourcing, memory fetch, and operand-format conversion.

## Control Flow
`fp_scan` begins by reading the instruction stream from the emulated PC and rejecting non-FPU opcodes via `fp_nonstd`. For FPU opcodes it fetches the first two words, decodes the broad class (conditional vs move vs general op), and then follows one of several subpaths. Source operands are gathered either from FP registers, general registers, or memory, converted into internal extended format, and placed in temporary `FPDATA` slots. `fp_getdest` then fetches the destination FP register and uses a 128-entry jump table to call the correct arithmetic or move helper. Special cases include `fmovecr`, single/double-precision forced-rounding variants, and unsupported packed formats.

## Dependencies
Dependencies are `fp_emu.h` for state layout, `fp_decode.h` for most decode mechanics, `fp_entry.S` register helpers, and the arithmetic/move/condition symbols implemented in the other emulator files.

## Integration Points
`fp_entry.S` enters the emulator through `fp_scan`, making this file the front-end coordinator for the whole subsystem. Every other `.S` or `.c` file in `math-emu` is reached through one of its dispatch tables or helper jumps.

## Risks
The file’s dispatch tables and addressing-mode paths are dense and easy to misalign with opcode encodings. Because it mixes instruction fetch, PC advancement, source conversion, and final dispatch, a bug here can affect every emulated instruction class. Unsupported operations often map to `fp_ill` or stubs, so completeness is limited.

## Test/Build Signals
Build signal: successful assembly of all jump tables and references to helper symbols across the emulator. Runtime signals are broad correctness of instruction decoding, proper PC advancement, and valid source/destination handling for all supported FPU opcodes.

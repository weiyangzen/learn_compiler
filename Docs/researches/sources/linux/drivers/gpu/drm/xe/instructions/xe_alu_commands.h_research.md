# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_alu_commands.h

## Purpose
This header defines command-stream ALU opcodes and operand encodings used when constructing MI math or related GPU command sequences.

## Important APIs/data structures
- `CS_ALU_OPCODE_*` constants encode operations such as noop, fence read/write, load variants, arithmetic, bitwise operations, shifts, store variants, and indirect access.
- Operand macros such as `CS_ALU_OPERAND_REG(n)` and accumulator/register constants encode source and destination operands.
- It includes `instructions/xe_instr_defs.h` for common instruction bit helpers.

## Control flow
There is no executable control flow. Command emitters combine opcodes and operands into GPU batch dwords; the GPU command streamer executes the encoded ALU sequence.

## Dependencies
The header depends on Xe instruction-definition macros and ultimately on register bit helper definitions.

## Integration points
MI math command builders and low-level batch emitters use these constants to generate correct command-stream ALU programs.

## Risks
Opcode values are hardware command ABI. Incorrect operand encoding can make command streams compute wrong values or be rejected/hang. The header should stay synchronized with the GPU command specification.

## Test/build signals
Build coverage is any batch builder including ALU macros. Runtime signals include correct MI math execution in tests that use semaphores, register arithmetic, or indirect command computations.

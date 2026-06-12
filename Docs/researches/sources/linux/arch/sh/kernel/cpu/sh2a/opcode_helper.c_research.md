# Research: sources/linux/arch/sh/kernel/cpu/sh2a/opcode_helper.c

## Purpose
Determines whether an SH-2A instruction encoding occupies 16 or 32 bits so trap and decode code can advance the PC correctly.

## Important APIs/Data Structures
- Function `instruction_size()`.

## Control Flow
The helper checks a few masked opcode patterns first for common 32-bit cases, then checks special bit-operation encodings, and otherwise falls back to the normal 16-bit SH instruction size.

## Dependencies
- Includes <linux/kernel.h>
- Includes <asm/processor.h>

## Integration Points
- Integrated from the SH architecture boot, trap, or device-registration path.

## Risks
Instruction-size decoding must be exact. Advancing the PC by the wrong amount desynchronizes trap recovery and can make otherwise valid SH-2A binaries fail unpredictably.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.

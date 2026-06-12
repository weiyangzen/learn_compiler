# Research: sources/linux/arch/powerpc/include/asm/ppc-opcode.h

## Purpose
Acts as the central PowerPC instruction-encoding catalog for C and assembly code that needs to recognize instructions, synthesize raw opcodes, or emit exact instruction words even when the assembler lacks mnemonic support.

## Important APIs/data structures
The file defines register-number aliases, immediate-field helpers (`IMM_*`), opcode and extended-opcode constants (`OP_*`, `OP_*_XOP_*`), mask/value pairs for instruction recognition, and a large family of field-composition helpers such as `___PPC_RA()`, `__PPC_SPR()`, and `__PPC_SH64()`. Its main output layer is the `PPC_RAW_*` family that builds 32-bit instruction words and the `PPC_*` stringified `.long` wrappers used in inline assembly.

## Control flow
This header is macro-only, so its "flow" is compositional: callers choose constants for registers/immediates, feed them through field helpers, and OR them with base opcodes to construct the final instruction word. Recognition users pair the mask macros and opcode constants with decoder helpers from other headers, while emission users rely on the `stringify_in_c(.long ...)` wrappers when toolchains do not understand newer mnemonics.

## Dependencies
It depends on `asm/asm-const.h` and on the surrounding inline-assembly environment that provides helpers like `stringify_in_c`. Some consumers also pair these definitions with separate disassembly helpers for extracting opcodes and xops from an existing instruction.

## Integration points
This header is used by probes, patching/alternative code, low-level MMU and barrier code, instruction recognizers, and assembly glue that must express newer ISA features portably. The 32-bit versus 64-bit alias layer (`PPC_RAW_STL`, `PPC_RAW_LL`, `PPC_RAW_CMPLI`) makes it a shared interface across both PowerPC ABIs.

## Risks
A single bit-placement mistake produces a valid integer but the wrong instruction, which can be catastrophic in trap, MMU, or synchronization paths. The file also spans multiple ISA generations, so it is easy to emit an instruction that assembles correctly but is not valid on the target CPU or assembler toolchain.

## Test/build signals
Build coverage is broad because many low-level headers include these opcode definitions. Runtime confidence comes from successful instruction decoding and from features such as kprobes, TLB maintenance, barriers, and patching frameworks behaving correctly on the CPU families that consume each encoding family.

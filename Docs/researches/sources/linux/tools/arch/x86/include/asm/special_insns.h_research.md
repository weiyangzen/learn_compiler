# Research: sources/linux/tools/arch/x86/include/asm/special_insns.h

## Purpose
`special_insns.h` exposes a tool-side inline wrapper for the x86 `MOVDIR64B` instruction.

## Important APIs/Data Structures
- `movdir64b(void *dst, const void *src)` emits the instruction as raw bytes.
- Local anonymous 64-byte struct pointer types tell the compiler the memory access width for source and destination.
- The destination is both passed in `%rax` and represented as a memory output; the source is passed in `%rdx` and represented as a memory input.

## Control Flow
The helper performs one inline assembly instruction and returns. It has no branching or fallback path.

## Dependencies
- Depends on x86 inline assembly and the `MOVDIR64B` encoding.
- Used by `io.h` for `iosubmit_cmds512()`.
- Callers must ensure CPU support and 64-byte destination alignment.

## Integration Points
- Bridges generic-looking MMIO submission code to a special x86 instruction.
- Lets shared tool/kernel-adjacent code use the same helper name without pulling in full kernel special instruction headers.
- The memory operands intentionally inform the compiler about the accessed objects to prevent unsafe reordering.

## Risks
- Executing on a CPU without MOVDIR64B support will fault.
- Misaligned destination violates the instruction contract.
- Raw byte encoding bypasses assembler mnemonic validation, so encoding changes must be reviewed carefully.

## Test/Build Signals
- Build signal is successful compilation with x86 inline assembly.
- Runtime tests need CPU feature gating and a valid aligned destination.
- Disassembly should show `movdir64b` or the expected byte sequence.

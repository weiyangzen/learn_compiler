# Research: sources/linux/arch/x86/include/asm/nops.h

## Purpose
Defines canonical x86 NOP instruction byte sequences of various lengths for use by alternatives patching, tracing, and alignment code.

## Important APIs/Data Structures
- `BYTES_NOP1` through `BYTES_NOP8` on 32-bit and through `BYTES_NOP11` on 64-bit provide the raw byte encodings.
- `ASM_NOP1` through `ASM_NOP8`, plus `ASM_NOP9` to `ASM_NOP11` on 64-bit, expose assembly-string forms.
- `ASM_NOP_MAX` and the exported `x86_nops[]` table let code choose the largest available sequence.

## Control Flow
- The header selects different NOP tables for 32-bit and 64-bit mode because GAS emits different canonical sequences in each environment.

## Dependencies
- Depends on `asm/asm.h` for `_ASM_BYTES()`.

## Integration Points
- Shared by alternatives patching, tracing, alignment padding, and any code that needs exact-length instruction replacement slots.

## Risks
- These sequences must remain architecturally valid and length-correct. A wrong byte sequence would corrupt patched instruction streams.
- The comment explains that some longer forms are hand-chosen because GAS would otherwise emit multiple smaller NOPs.

## Test/Build Signals
- The split by `CONFIG_64BIT` is the main build signal.
- Patchable-code users such as alternatives and tracing implicitly validate the correctness of these encodings.

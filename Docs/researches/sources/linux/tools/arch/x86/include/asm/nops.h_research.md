# Research: sources/linux/tools/arch/x86/include/asm/nops.h

## Purpose
`nops.h` defines canonical x86 NOP byte sequences used by alternatives, tracing, and code patching.

## Important APIs/Data Structures
- `BYTES_NOP1` through `BYTES_NOP8` are available for 32-bit builds.
- 64-bit builds add `BYTES_NOP9`, `BYTES_NOP10`, and `BYTES_NOP11`.
- `ASM_NOP*` macros convert byte lists into assembler byte directives through `_ASM_BYTES`.
- `ASM_NOP_MAX` records the largest available NOP sequence length.
- `x86_nops[]` is declared for C consumers.

## Control Flow
There is no runtime control flow. Compile-time conditionals select the 32-bit or 64-bit NOP table based on `CONFIG_64BIT`.

## Dependencies
- Includes `asm/asm.h` for `_ASM_BYTES`.
- Depends on x86 assembler encoding support and alternative patching conventions.
- The C declaration is hidden from assembler by `#ifndef __ASSEMBLER__`.

## Integration Points
- Used by alternative instruction patching to fill replaced instruction slots.
- Tracing and dynamic patching code can use `x86_nops[]` for length-specific padding.
- Assembly sources can use `ASM_NOP*` constants directly.

## Risks
- Incorrect byte sequences can decode as non-NOP instructions or have unintended side effects.
- 32-bit and 64-bit tables differ; using the wrong table can produce unsupported encodings.
- Long NOPs must remain compatible with the minimum CPU requirements expected by the kernel/tool configuration.

## Test/Build Signals
- Assembly build catches malformed `_ASM_BYTES` output.
- Runtime patching tests should verify that padded code executes identically.
- Disassembly of generated objects should show expected NOP lengths and encodings.

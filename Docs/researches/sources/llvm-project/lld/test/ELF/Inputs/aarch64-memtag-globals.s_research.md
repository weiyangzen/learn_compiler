# Research: sources/llvm-project/lld/test/ELF/Inputs/aarch64-memtag-globals.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/aarch64-memtag-globals.s` is a ELF auxiliary input object source for tls, relocation, reloc, memtag behavior on aarch64, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. # Generated with: # # - clang <input_file.c> -fsanitize=memtag-globals -O2 -S -fPIC -o - \

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.bss`, `.rodata,"a",@progbits`, `.data`, `.tbss,"awT",@nobits`, `".note.GNU-stack","",@progbits`; exported or referenced symbols include `get_address_to_tls_global`, `get_address_to_hidden_tls_global`, `global`, `global_untagged`, `const_global`, `hidden_attr_global`, `hidden_attr_const_global`, `pointer_to_global`, `pointer_inside_global`, `pointer_to_global_end`, `pointer_past_global_end`, `pointer_to_global_untagged`, `pointer_to_const_global`, `hidden_const_global`; notable directives/attributes include `.globl get_address_to_tls_global // -- Begin function get_address_to_tls_global`, `.type get_address_to_tls_global,@function`, `.globl get_address_to_hidden_tls_global // -- Begin function get_address_to_hidden_tls_global`, `.type get_address_to_hidden_tls_global,@function`, `.type global,@object`, `.globl global`, `.type global_untagged,@object // @global_untagged`, `.globl global_untagged`, `.type const_global,@object // @const_global`, `.globl const_global`; relocations named in the file include none visible in this file. The file has 417 source lines and exercises themes: tls, relocation, reloc, memtag, version, visibility.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `get_address_to_tls_global`, `get_address_to_hidden_tls_global`, `global`, `global_untagged`, `const_global`, `hidden_attr_global`, `hidden_attr_const_global`, `pointer_to_global`, `pointer_inside_global`, `pointer_to_global_end`, `pointer_past_global_end`, `pointer_to_global_untagged`, `pointer_to_const_global`, `hidden_const_global` are consumed by parent tests. Instruction/control-transfer cues visible in the source include `x29`, `x0`, `x1`, `x8`, `.c"`, `w0`.

## Dependencies
target assumptions: aarch64, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
TLS model, section alignment, and relocation relaxation are architecture-sensitive; processor feature notes and landing-pad instructions must stay synchronized; relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `aarch64, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.

# Research: sources/llvm-project/bolt/test/X86/Inputs/shorten_mov.s

## Purpose
This assembly fixture tests BOLT instruction shortening for `movabs` immediates. It presents several 64-bit immediate moves whose values vary in whether they can be encoded more compactly.

## Important APIs/Data Structures
The only function is `foo`. It contains repeated `movabs` instructions loading `%rax` with `0x1111`, `0x11112222`, `0x111112222`, `-1`, and `0x7fffffffffffffff`, followed by `ret`.

## Control Flow
`foo` is straight-line code. Each move overwrites `%rax`, so the final architectural return value is the last immediate, but the fixture's purpose is encoding transformation rather than runtime computation.

## Dependencies
The file depends on x86-64 immediate move encodings and assembler support for `movabs`. It has no external symbols or data sections.

## Integration Points
BOLT integrates this input with MC instruction decoding/encoding and peephole optimizations that shrink instructions when an immediate fits a shorter form. It also tests that shortening respects signedness and immediate-width constraints.

## Risks
Incorrect shortening can sign-extend or zero-extend differently from `movabs`, especially for boundary values such as `-1` and `0x7fffffffffffffff`. Changing instruction sizes also affects following addresses and relocations in larger tests.

## Test/Build Signals
Signals are successful assembly and rewritten disassembly showing only safe shortening decisions. The large immediates should remain semantically equivalent after any encoding changes.

# Research: sources/llvm-project/lld/test/COFF/reloc-discarded-early.s

## Purpose
Checks that relocations from an early-discarded section are tolerated when debug linking permits that section class. The fixture is intentionally tiny so it isolates the policy difference from ordinary relocation and section layout complexity.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -debug`, `.drectve`, discarded sections, entry symbol `__ImageBase`, console subsystem selection, and relocation processing.

## Control Flow
The assembly object is assembled for x86_64 Windows and linked with entry `__ImageBase`, console subsystem, and debug info enabled. The command has no FileCheck output because successful completion is the behavior under test: LLD should identify the section as discarded early and avoid treating its relocation as an output-image relocation error.

## Dependencies
Uses x86_64 COFF directive-section handling, early discarded-section classification, and the debug-mode relocation filtering path. It depends only on LLVM test tools and does not need fixture files outside this source.

## Integration Points
Protects startup relocation scanning from flagging benign relocations in sections removed before output layout. This complements `reloc-discarded-early2.s`, which checks that the same general situation can still be diagnosed when it is not in the tolerated debug case.

## Risks
Over-reporting discarded-section relocations can break links containing compiler or assembler directive sections. Under-reporting would be equally risky if the same tolerance leaked into live sections, because invalid references could reach the final image.

## Test/Build Signals
The absence of a linker error under `-debug` is the signal. A regression would normally show up as `relocation against symbol in discarded section` during the lit command.

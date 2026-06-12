# Research: sources/llvm-project/lld/test/COFF/Inputs/object.s

## Purpose
Assembly object defining function `f` and exporting it through a `.drectve` section. It tests object-embedded export directives.

## Important APIs/Data Structures
Uses `.def f`, global `f`, function label with `retq $0`, and `.section .drectve,"rd"` containing ASCII ` /EXPORT:f`.

## Control Flow
The assembler emits a normal function plus linker directive. lld parses `/EXPORT:f` from `.drectve`, exports `f`, and removes the directive section from output.

## Dependencies
Depends on COFF `.def` metadata, directive parsing, and export table generation.

## Integration Points
Used by export tests that verify exports can originate from object directives rather than command-line options or DEF files.

## Risks
Changing directive spelling or section flags can prevent lld from seeing the export. `retq $0` is target-specific.

## Test/Build Signals
Expected signals are an exported symbol `f` in the output and no retained `.drectve` section.


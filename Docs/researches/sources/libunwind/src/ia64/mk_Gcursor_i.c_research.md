# Research: sources/libunwind/src/ia64/mk_Gcursor_i.c

## Purpose
- This file is a generator utility used to produce the cursor-offset header consumed by IA-64 assembly sources such as `Ginstall_cursor.S`.
- It converts selected `struct cursor` field offsets into assembler-readable marker lines.

## Important APIs/Data Structures
- The only executable API is the program `main()`.
- Its core macro is `OFFSET(sym, offset)`, which emits a special `->"SYMBOL" VALUE` line through inline assembly for later post-processing.
- The important referenced data structure is `struct cursor`, especially offsets for `ip`, `pr`, `bsp`, `psp`, saved-register locations, floating-point location blocks, and `sigcontext_addr`.

## Control Flow
- `main()` sequentially emits offsets for all cursor fields the assembly resume code needs, including location-array spacing and the signal-context-address field.
- There is no branching beyond that sequence; the program's output is entirely deterministic given the compiled `struct cursor` layout.

## Dependencies
- The file depends on `libunwind_i.h` for the full cursor definition and on the compiler accepting the inline-assembly emission pattern used by libunwind's header-generation pipeline.
- It also depends on the post-processing script `mk_cursor_i` to turn its marker lines into a consumable C header.

## Integration Points
- The generated offsets feed `Gcursor_i.h` or `Lcursor_i.h`, which are included by `Ginstall_cursor.S` and `Linstall_cursor.S`.
- Any change to `struct cursor` that affects the assembly-visible fields must be reflected by rerunning this generator as part of the build pipeline.

## Risks
- If the generator and post-processor are not run after cursor-layout changes, the assembly resume path will silently use stale offsets.
- The output format is intentionally custom, so toolchain changes that affect the inline-assembly emission pattern could break header generation.

## Test/Build Signals
- The main build signal is successful execution producing `->"..."` marker lines that the shell post-processor can consume.
- A second signal is successful assembly of `Ginstall_cursor.S` against the generated header, which indirectly verifies these offsets are complete and syntactically correct.

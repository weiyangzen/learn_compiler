# Research: sources/llvm-project/lldb/test/API/functionalities/inline-sourcefile/Makefile

## Purpose
Build recipe for the inline-sourcefile DWARF test.

## Important APIs and Data Structures
Sets `C_SOURCES := main.c`, adds `-gdwarf-5`, includes `Makefile.rules`, adds `inline.o`, and compiles `.ll` files to objects.

## Control Flow
The harness compiles `main.c`, compiles `inline.ll` to `inline.o`, links both, and produces an executable with embedded source text in DWARF.

## Dependencies
Depends on the listed `main.c`, `inline.ll`, a compiler that accepts LLVM IR, and shared make rules.

## Integration Points
Feeds `TestInlineSourceFiles.py`, which lists source for function `f` from inline DWARF source.

## Risks
DWARF version or object rules are essential; removing `-gdwarf-5` or `inline.o` breaks the source-listing scenario.

## Test and Build Signals
A successful build lets LLDB stop in `f` and `list f` prints embedded source text.

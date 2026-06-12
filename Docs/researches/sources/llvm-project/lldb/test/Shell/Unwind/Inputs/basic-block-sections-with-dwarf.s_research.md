# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/basic-block-sections-with-dwarf.s

## Purpose
Assembly fixture for unwinding through code built with basic block sections and DWARF information.

## Important APIs/Data Structures
Defines split labels for `baz`, `bar`, `foo`, several `foo.__part.N` fragments, `main`, and DWARF compile-unit metadata.

## Control Flow
Parent unwind tests assemble/link this fixture, stop in a split function region, and verify LLDB can recover the correct function and call stack across fragmented basic blocks.

## Dependencies
Depends on assembler/linker support for the encoded sections and LLDB DWARF unwind parsing.

## Integration Points
Feeds LLDB unwind and symbol-context tests for split machine/basic-block sections.

## Risks
Label ranges and DWARF address ranges are tightly coupled. Moving instructions or labels can change the unwind plan and function context.

## Test/Build Signals
No local RUN lines; parent checks validate unwinding and symbol contexts from the assembled fixture.

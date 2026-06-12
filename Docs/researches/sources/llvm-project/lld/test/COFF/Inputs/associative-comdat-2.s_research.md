# Research: sources/llvm-project/lld/test/COFF/Inputs/associative-comdat-2.s

## Purpose
Creates a COMDAT symbol `foo` and an associative read-only COMDAT section that should be kept or discarded with `foo`.

## Important APIs/Data Structures
Uses `.section .rdata,"dr",associative,foo` containing a `.quad foo`, and `.section .data,"dw",discard,foo` defining global `foo` with value 42.

## Control Flow
Assembler emits a leader COMDAT and an associative dependent COMDAT; linker tests merge or garbage-collect the leader and verify the associated section follows.

## Dependencies
Depends on COFF COMDAT assembly syntax and linker associative COMDAT handling.

## Integration Points
Used by COFF tests for COMDAT selection, associative retention, and GC behavior.

## Risks
If the association target or selection kind changes, tests no longer exercise dependent-section discard semantics.

## Test/Build Signals
Signals are successful assembly and link checks that verify `foo_assoc`-style data is present or absent with its leader.

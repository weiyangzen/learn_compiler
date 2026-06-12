# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-global-gc.s

## Purpose
Defines a COMDAT data symbol `__wc_mb_cur` for PDB global/garbage-collection tests. It checks whether global data records survive or are removed consistently with section liveness.

## Important APIs/Data Structures
Uses `.section .data,"dw",one_only,__wc_mb_cur`, global `__wc_mb_cur`, and `.long 42`.

## Control Flow
The object contributes a one-only data COMDAT. lld's garbage collection or PDB global emission logic decides whether this global appears based on references and GC settings.

## Dependencies
Depends on COFF COMDAT data handling, lld `/opt:ref`-style garbage collection, and PDB global symbol emission.

## Integration Points
Used with PDB globals tests that need a data COMDAT susceptible to GC.

## Risks
Changing from COMDAT to regular data would remove GC-specific behavior. The symbol name resembles CRT state and may be asserted exactly.

## Test/Build Signals
Expected checks show `__wc_mb_cur` present or absent in linked/PDB output according to GC liveness.


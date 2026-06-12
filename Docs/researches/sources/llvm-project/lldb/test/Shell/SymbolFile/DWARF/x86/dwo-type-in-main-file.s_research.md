# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwo-type-in-main-file.s

## Purpose
This split-DWARF test verifies that LLDB can resolve a type kept in the main object while variable/debug information is split into a DWO file. The queried variable is `a`.

## Important APIs/Data Structures
The assembly conditionally emits a main object and a DWO file. Sections include `.debug_addr`, `.debug_info`, `.debug_abbrev`, `.debug_info.dwo`, and `.debug_abbrev.dwo`. The type `A` and member `b` must be connected so `a` prints correctly.

## Control Flow
The test creates a temporary directory, assembles `obj.o` with `--defsym MAIN=0`, assembles `dwo-type-in-main-file-cu2.dwo` with `--defsym DWO=0`, and launches LLDB on `obj.o` with `target var a`.

## Dependencies
Depends on `llvm-mc`, LLDB split-DWARF file discovery, and FileCheck.

## Integration Points
This integrates skeleton/DWO loading with type resolution across main-object and DWO-contained DIEs.

## Risks
Risks include assuming all types live in the DWO, failing to merge type contexts, or printing `a` as incomplete.

## Test and Build Signals
Passing signal is `(A) a = (b = 47)`.

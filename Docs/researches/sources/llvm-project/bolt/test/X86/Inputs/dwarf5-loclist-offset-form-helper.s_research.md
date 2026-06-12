# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-loclist-offset-form-helper.s

## Purpose
This helper input tests DWARF v5 location lists referenced by section offsets rather than purely by loclist indices. It represents `helper.cpp` with `fooVar`, `useFoo(int *)`, and optimized `foo(int)`.

## Important APIs/Data Structures
Runtime symbols are `_Z6useFooPi`, `_Z3fooi`, and `fooVar`. `.debug_loclists` contains one offset-table entry and one `DW_LLE_offset_pair` list that describes a value first in `%edi` and later in `%eax`. The debug DIE tree includes a global variable, an abstract inlined `useFoo`, a concrete `foo`, a local variable `x`, and an inlined-subroutine DIE.

## Control Flow
`useFoo` increments `*x` by four. `foo` is optimized to `leal 4(%rdi), %eax` and returns. The debug metadata preserves the source-level call to `useFoo(&x)` through abstract-origin and inline DIEs even though the machine code has no call.

## Dependencies
The file depends on `.debug_loclists`, `.debug_addr`, `DW_FORM_addrx`, string-offset tables, and labels spanning both functions. One local variable location is encoded as a direct section offset to `.Ldebug_loc0`.

## Integration Points
This file pairs naturally with the loclist-offset-form main input. BOLT's integration point is rewriting function ranges and loclist contents while preserving section-offset location references that do not behave like simple loclistx indices.

## Risks
The loclist range offsets are relative to `.Lfunc_begin0`, even for ranges in `_Z3fooi`, so moving or splitting functions can expose base-address assumptions. Converting section-offset locations into indexed locations accidentally would change the case this input is meant to test.

## Test/Build Signals
A valid assembly should contain the three runtime symbols, a `.debug_loclists` section with one entry, and a `.debug_addr` table for `fooVar`, `_Z6useFooPi`, and `_Z3fooi`. A useful signal is a DWARF dump where the variable location still resolves from `.Ldebug_loc0`.

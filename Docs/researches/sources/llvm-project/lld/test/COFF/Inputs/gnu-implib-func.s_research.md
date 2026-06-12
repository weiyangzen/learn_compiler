# Research: sources/llvm-project/lld/test/COFF/Inputs/gnu-implib-func.s

## Purpose
Defines the function-import member of a GNU-style import library for symbol `func`. It tests function thunk handling plus the `__imp_func` import pointer entry.

## Important APIs/Data Structures
Important symbols and sections are `func`, `__imp_func`, `.idata$4`, `.idata$5`, `.idata$6`, `.idata$7`, `_head_test_lib`, and the hint/name string `func`. The code thunk uses an indirect jump through `__imp_func`.

## Control Flow
A client reference to `func` extracts this member. The thunk branches through the IAT slot, while idata contributions provide INT/IAT entries and force extraction of the import descriptor head/tail through `_head_test_lib`.

## Dependencies
Depends on assembler support for COFF `.rva`, archive member extraction, companion GNU import head/tail objects, and lld import table construction.

## Integration Points
Used with generated or archived MinGW import library fixtures to validate that lld-link accepts GNU import members and can satisfy both direct function calls and `__imp_` references.

## Risks
Changing the thunk symbol name or the `.idata$7` relocation changes archive extraction behavior. The fixture assumes the target supports the `jmp *__imp_func` spelling and COFF idata sorting.

## Test/Build Signals
Good signals are a linked image with `func` resolved via an import thunk, an IAT slot named `func`, and no unresolved `_head_test_lib`/`__imp_func` symbols.


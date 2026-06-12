# Research: sources/linux/lib/ucmpdi2.c

## Purpose
This file provides the libgcc-style unsigned 64-bit comparison helper `__ucmpdi2()` for targets that need compiler runtime support.

## Important APIs/Data Structures
The exported symbol is `word_type notrace __ucmpdi2(unsigned long long a, unsigned long long b)`. It uses `DWunion` from `linux/libgcc.h` to access high and low 32-bit halves.

## Control Flow
The function compares high halves first. If `a` is lower it returns `0`; if higher it returns `2`. If high halves are equal, it compares low halves with the same return convention. Equal values return `1`.

## Dependencies
The file depends on module export support and `linux/libgcc.h` definitions for `word_type` and `DWunion`.

## Integration Points
Compiler-generated code can call this helper when native 64-bit unsigned comparison support is not directly available. The symbol is exported for other kernel objects/modules.

## Risks
The return convention is not a normal C comparator; callers expect libgcc's 0/1/2 encoding. The helper is marked `notrace` to avoid tracing recursion in compiler runtime code.

## Test/Build Signals
Build success exposes `__ucmpdi2`. Runtime confidence comes from successful linkage and correct compiler-emitted comparison behavior on architectures that require the helper.

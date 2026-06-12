# Research: sources/gcc/libgfortran/intrinsics/mvbits.c

## Purpose
This file implements the `MVBITS` intrinsic for multiple integer kinds using self-inclusion and macro specialization.

## Important APIs/Data Structures
When included with `SUB_NAME`, `TYPE`, and `UTYPE` defined, it emits one function such as `mvbits_i4`. The outer compilation pass includes itself repeatedly to generate 1-, 2-, 4-, 8-, and optionally 16-byte integer variants.

## Control Flow
Each generated function computes a length mask for the selected bit field, extracts the source bit slice from `FROM`, shifts it into position for `TO`, clears the destination bit range in the original `TO`, and then ORs the new and preserved bits together. The full-width case is special-cased to avoid undefined behavior in mask construction.

## Dependencies
It depends on `libgfortran.h` when compiled as the outer file, and on macro definitions when recursively included.

## Integration Points
This is a classic libgfortran pattern for emitting near-identical scalar intrinsics across integer kinds. The comment notes it would ideally be replaced by a compiler builtin in the future.

## Risks
Bit operations are compact but sensitive to undefined-shift edges, which the full-width mask case partially addresses. Because the file is self-including, accidental edits to the macro protocol can break every emitted variant at once.

## Test/Build Signals
Tests should cover full-width copies, zero and nonzero lengths, overlapping source/destination bit positions, and every supported integer kind.

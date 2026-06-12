# Research: sources/linux/arch/microblaze/lib/libgcc.h

## Purpose
Declares the small word/union types shared by MicroBlaze libgcc replacement helpers.

## Important APIs/Data Structures
Defines `word_type`, `UWtype`, `DWunion`, and related signed/unsigned split views for 64-bit arithmetic implemented in C.

## Control Flow
There is no runtime flow; the header provides compile-time layout for helper routines such as shifts, multiply, and compare.

## Dependencies
Depends on `<asm/byteorder.h>` for endianness-sensitive union layout.

## Integration Points
Included by the C arithmetic helper files in this directory.

## Risks
Incorrect union layout would break all 64-bit helper semantics on one endianness variant.

## Test/Build Signals
Build signal is successful compilation of the libgcc-style helpers that include it.

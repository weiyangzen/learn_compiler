# Research: sources/linux/arch/arm64/lib/strcmp.S

## Purpose
This file implements an optimized ARM64 `strcmp` that compares two NUL-terminated strings using word-at-a-time scanning and alignment-aware paths.

## Important APIs/Data Structures
The exported API is `strcmp`, via `__pi_strcmp`. The implementation uses repeated-byte constants, syndrome generation for differences or NULs, and separate aligned and misaligned state variables.

## Control Flow
The function first tries mutually aligned fast paths, scanning 8-byte chunks while testing both for byte differences and embedded NULs. If the inputs are misaligned, it realigns one side logically and reconstructs comparison windows. Once a mismatch or terminator is found, it derives the signed result from the first differing byte lane.

## Dependencies
It depends on ARM64 assembler support and is built via [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This routine is part of the architecture string library alongside `strncmp`, `strlen`, and `strnlen`, sharing the same word-at-a-time design style.

## Risks
The main risks are misaligned path bugs, endian-specific syndrome handling, and returning the wrong sign when NUL detection and difference detection interact in the same word.

## Test/Build Signals
Signals are correct ordering across equal strings, prefix relationships, mismatches in aligned and misaligned positions, and consistent behavior on endian variants.

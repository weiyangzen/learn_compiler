# Research: sources/linux/include/vdso/const.h

## Purpose
This header exposes constant-construction helpers to vDSO code through the UAPI constant header.

## Important APIs/Data Structures
It does not define new data structures. It makes `_AC`, `UL`, `ULL`, alignment, and related constant macros available by including the UAPI constant definitions.

## Control Flow
There is no runtime flow; the header supports compile-time constant expression generation.

## Dependencies
It includes the relevant UAPI Linux constant header.

## Integration Points
It underpins vDSO bit, alignment, and page-size macros used by generic vDSO code.

## Risks
Any mismatch with UAPI constant helpers can break assembly/C dual-use expressions. The header must remain lightweight for vDSO build constraints.

## Test/Build Signals
Signals include successful compilation of both C and assembly-adjacent vDSO includes that rely on constant macros.

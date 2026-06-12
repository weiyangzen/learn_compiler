# Research: sources/linux/lib/raid6/neon.h

## Purpose

Declares ARM NEON RAID6 generated syndrome functions and NEON recovery inner routines.

## Important APIs and Data Structures

- Prototypes `raid6_neon{1,2,4,8}_gen_syndrome_real()` and `_xor_syndrome_real()`.
- Prototypes `__raid6_2data_recov_neon()` and `__raid6_datap_recov_neon()`.

## Control Flow

- No runtime flow; the header defines the boundary between guarded wrappers and SIMD-compiled implementations.
- Callers pass disk count, byte length, pointer arrays, and GF multiplication tables.

## Dependencies

- Included by NEON wrapper and recovery implementation files.
- Depends on `uint8_t` being available from including context.

## Integration Points

- Connects Makefile-generated NEON syndrome code and hand-written recovery inner code to safe wrappers.
- Keeps the kernel SIMD critical section outside the intrinsics-heavy code.

## Risks

- Prototype drift can break generated-code linkage.
- The header cannot enforce 16-byte multiple assumptions used by inner recovery loops.

## Test and Build Signals

- Build signal is successful linkage of NEON generated and handwritten objects.
- Runtime signal is NEON generation and recovery backends passing parity/recovery tests.

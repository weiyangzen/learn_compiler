# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-util.h

## Purpose

`pvrusb2-util.h` provides small endian packing and unpacking macros used by pvrusb2 command code. It centralizes byte layout for 32-bit little-endian and big-endian values stored in byte buffers.

## Important APIs and Data Structures

The macros are `PVR2_DECOMPOSE_LE`, `PVR2_DECOMPOSE_BE`, `PVR2_COMPOSE_LE`, and `PVR2_COMPOSE_BE`. They write or read four bytes at a buffer offset and cast composed results to `u32`.

No functions or structures are defined.

## Control Flow

The macros expand inline at call sites. Decompose macros write four bytes into a target array. Compose macros read four bytes and combine them into a 32-bit value.

## Dependencies

The header assumes `u32` is available from surrounding kernel includes. It has no explicit include of its own beyond the include guard.

## Integration Points

`pvrusb2-hdw.c` uses the little-endian helpers for FX2 register write and read command buffers. Other command-building code can use the same macros to avoid duplicating shifts and masks.

## Risks

The macros do not bounds-check the target buffer or validate the offset. They also evaluate buffer and index expressions multiple times in compose macros, so callers should pass simple expressions. Endianness is manual and independent of host CPU byte order, which is appropriate for command protocol buffers but must be used deliberately.

## Test and Build Signals

Build coverage catches only missing type definitions. Functional signals are command-level: register writes should send expected byte order, register reads should reconstruct expected values, and no out-of-bounds writes should occur in fixed-size command buffers.

# Research: sources/linux/drivers/staging/media/ipu7/ipu7-cpd.h

## Purpose
Declares the IPU7 CPD firmware package validation and binary extraction APIs.

## Important APIs/Data Structures
Forward-declares `struct ipu7_device`. `ipu7_cpd_validate_cpd_file()` validates a CPD package in memory. `ipu7_cpd_copy_binary()` copies a named binary from a CPD package to a code region and returns its entry point.

## Control Flow
No implementation flow is present. Callers should validate the CPD buffer before copying named binaries.

## Dependencies
Depends on `u32` availability from included kernel context; the header itself does not include `linux/types.h`.

## Integration Points
Implemented by `ipu7-cpd.c` and used by firmware loading/authentication setup around IPU7 boot.

## Risks
The header relies on transitive type includes for `u32`; standalone inclusion could fail if a caller has not included Linux types first.

## Test/Build Signals
Build/link validation occurs when CPD APIs are called. Runtime validation is visible through CPD validation logs and successful binary copy/entry extraction.

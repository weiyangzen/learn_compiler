# Research: sources/linux/arch/um/drivers/cow.h

## Purpose
Public interface for UML copy-on-write block image helpers.

## Important APIs/data structures
Declares COW header read/write helpers, `cow_sizes`, `init_cow_file`, and `file_reader`.

## Control flow
Callers in `ubd_kern.c` use these functions to detect whether an image is a backing file or a COW wrapper, validate metadata, compute bitmap/data offsets, and create new COW files.

## Dependencies
Depends only on basic UML integer types but is semantically tied to `cow_user.c` and `ubd_kern.c`.

## Integration points
Serves as the narrow interface between the reusable COW format code and the UBD driver.

## Risks
The declarations encode on-disk format assumptions. Any mismatch with `cow_user.c` would corrupt bitmap offsets or backing-file validation.

## Test/build signals
Signals are successful UBD image probing, COW creation, and reuse of existing images without format errors.

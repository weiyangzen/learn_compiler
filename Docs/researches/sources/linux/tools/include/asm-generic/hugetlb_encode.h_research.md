# Research: sources/linux/tools/include/asm-generic/hugetlb_encode.h

## Purpose
Defines generic huge-page size encoding constants for syscall flag fields.

## Important APIs/data structures
`HUGETLB_FLAG_ENCODE_SHIFT`, `HUGETLB_FLAG_ENCODE_MASK`, and named encodings from 16KB through 16GB.

## Control flow
There is no runtime flow; constants encode log2(page_size) into bits 26 through 31 by left-shifting the log value.

## Dependencies
Standalone guarded header with no includes.

## Integration points
Syscall-specific headers can alias these constants for mapping or memory-file flags that request hugetlb sizes.

## Risks
The constants only encode sizes; callers must still validate kernel and platform support. Incorrect composition with other flag bits can corrupt the encoded size field.

## Test/build signals
Compile-time tests can verify masks and known encodings; integration signals come from tools that pass huge-page flags to syscalls.

# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_ioctl_test.cpp

## Purpose
This Linux-only test validates ioctl request normalization and decoding used by sanitizer common ioctl interceptors.

## Important APIs/Data Structures
It includes `sanitizer_common_interceptors_ioctl.inc` with local no-op read/write range macros. Important APIs are `ioctl_init`, `ioctl_request_fixup`, `ioctl_lookup`, and `ioctl_decode`; important data is `ioctl_desc` with request type and size.

## Control Flow
A static initializer initializes ioctl metadata and references helper functions to avoid unused warnings. Tests normalize Linux input-event requests and decode representative KVM ioctl numbers, accounting for architecture-specific direction bits on MIPS and SPARC.

## Dependencies
The file is compiled only under `SANITIZER_LINUX`. It depends on Linux input headers, sanitizer platform limits, common interceptor support, and GoogleTest.

## Integration Points
Sanitizer ioctl interceptors use this metadata to decide which user buffers are read or written by kernel calls.

## Risks
The test is tightly bound to kernel ioctl encodings and sanitizer platform-limit tables. Architecture differences are handled for some values but could need updates as kernels or supported targets evolve.

## Test/Build Signals
Passing on Linux indicates ioctl descriptor initialization, request fixups, lookup tables, and generic numeric decoding work for the covered ioctl families.

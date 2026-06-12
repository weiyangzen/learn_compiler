# Research: sources/gcc/libsanitizer/hwasan/hwasan_memintrinsics.cpp

## Purpose
This file provides HWASan-aware `memset`, `memcpy`, and `memmove` entry points that validate source and destination ranges before delegating to libc implementations.

## Important APIs/Data Structures
The exported APIs are `__hwasan_memset`, `__hwasan_memcpy`, `__hwasan_memmove`, and the `*_match_all` variants. They rely on `CheckAddressSized<ErrorAction::Recover, ...>` and `GetTagFromPointer`.

## Control Flow
Each function performs recoverable tag checks on destination and, when applicable, source ranges, then calls the corresponding libc intrinsic. The `match_all` variants skip checks when the pointer already carries the supplied “match all” tag, mirroring specialized compiler instrumentation behavior.

## Dependencies
It depends on `hwasan.h`, `hwasan_checks.h`, `hwasan_flags.h`, `hwasan_interface_internal.h`, and libc `<string.h>`.

## Integration Points
Compiler-generated or interceptor-generated memory intrinsic calls can bind to these wrappers instead of directly to libc. The exported names are part of the internal interface header’s ABI.

## Risks
These wrappers are simple but hot. Any mismatch between compiler assumptions and the `match_all` skip logic could either add unnecessary overhead or miss invalid accesses.

## Test/Build Signals
The explicit exported wrapper set is the key build signal. Runtime validation comes from memory-intrinsic sanitizer tests that trigger source or destination tag mismatches.

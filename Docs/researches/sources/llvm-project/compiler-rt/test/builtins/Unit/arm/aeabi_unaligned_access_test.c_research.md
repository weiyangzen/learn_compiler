# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_unaligned_access_test.c

## Purpose
This is an ARM-only compiler-rt builtins unit test for AEABI unaligned memory helpers. It verifies that `__aeabi_uread4`, `__aeabi_uwrite4`, `__aeabi_uread8`, and `__aeabi_uwrite8` behave like byte-wise `memcpy` for unaligned addresses.

## Important APIs/Data Structures
The file declares the four AEABI helper functions directly. The main data fixtures are a constant byte string, two static destination buffers sized with `_Countof(source)`, and local `int`/`long long` values used as expected 4-byte and 8-byte memory images.

## Control Flow
`main()` calls `test_unaligned()`. `test_unaligned()` iterates offsets `0..6`, compares each unaligned read against a `memcpy` into a native integer, then writes fixed 8-byte and 4-byte values through the AEABI helpers and compares the resulting byte buffers against `memcpy` output. Any mismatch prints diagnostics and returns `1`.

## Dependencies
The test uses `<stdint.h>`, `<stdio.h>`, `<string.h>`, Clang's `_Countof`, and compiler-rt's AEABI symbols supplied by `%librt`.

## Integration Points
Lit directives require an ARM or ARMv6-M target and compile with `%clang_builtins %s %librt`. The test integrates with compiler-rt's ARM builtin runtime rather than using C compiler builtins.

## Risks
The expected byte pattern is host-endian because both the helper and `memcpy` reference operate on the target's native object representation. The 4-byte constant `0x414243444` exceeds 32 bits and is truncated when assigned to `int`, so intent depends on C conversion behavior. The diagnostic loop declares an unused outer `j`.

## Test/Build Signals
Passing signal is process exit `0`. Failures return `1` after printing the helper name, observed value, expected value, or first mismatching buffer offset.

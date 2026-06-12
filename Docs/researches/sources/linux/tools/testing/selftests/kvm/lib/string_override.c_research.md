# Research: sources/linux/tools/testing/selftests/kvm/lib/string_override.c

## Purpose
Provides small in-tree implementations of basic string and memory routines for guest code. The goal is to prevent compiler-generated out-of-line PLT calls from guest code, because KVM selftest guests do not support dynamic loading.

## Important APIs/Data Structures
- `memcmp()` compares byte ranges and returns the first byte difference.
- `memcpy()` copies bytes from source to destination and returns `dest`.
- `memset()` fills a byte range and returns `s`.
- `strnlen()` scans until NUL or the maximum count.

## Control Flow
Each function is a simple loop over bytes with no external calls. `memcmp()` exits early on the first difference. `memcpy()` and `memset()` decrement `count` until the range is complete. `strnlen()` advances until either `count` is exhausted or a NUL byte is observed.

## Dependencies
Only includes `<stddef.h>`. It intentionally avoids libc dependencies in the implementations.

## Integration Points
Linked into KVM selftest guest-capable objects so generic guest code can safely use common string helpers. It supports code such as ucall formatting, guest asserts, and architecture helpers when the compiler emits calls to these names.

## Risks
The implementations are minimal and do not handle overlap for `memcpy()`, matching standard `memcpy()` semantics. They are byte-at-a-time and not optimized for host-side performance, but correctness and linkability matter more for guest code.

## Test/Build Signals
Build success confirms the overrides satisfy unresolved string helper references. Runtime signal is absence of guest jumps into PLT or unmapped dynamic loader code when guest code uses these builtins.

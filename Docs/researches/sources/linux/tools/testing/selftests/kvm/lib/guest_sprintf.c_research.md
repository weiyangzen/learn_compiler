# Research: sources/linux/tools/testing/selftests/kvm/lib/guest_sprintf.c

## Purpose
This file provides guest-safe `snprintf`/`vsnprintf` support for KVM selftests. It avoids relying on host libc inside guest code and formats strings for guest assertions and ucalls.

## Important APIs/data structures
Exported APIs are `guest_vsnprintf()` and `guest_snprintf()`. Internal helpers include `isdigit()`, `skip_atoi()`, `number()`, and the `APPEND_BUFFER_SAFE` macro. Formatting flags mirror Linux-style integer formatting: zero padding, sign, plus, space, left justification, lowercase hex, and special prefixes.

## Control flow
`guest_vsnprintf()` walks the format string, copies ordinary characters, parses flags, field width, precision, length qualifier, and conversion type, then either emits character/string/pointer/count/literal percent output or calls `number()` for integer formatting. Buffer writes use `GUEST_ASSERT` bounds checks and the final terminator is written only after asserting space remains.

## Dependencies
The file depends on `test_util.h`, `kvm_util.h`, and `ucall_common.h` for guest assertion behavior and integer types. It uses `va_list`, `strnlen()`, and KVM selftest guest assert semantics.

## Integration points
Guest assertion and diagnostic code can use these functions to prepare messages before making ucalls to userspace. The supported format subset aligns with KVM selftest guest needs rather than full libc.

## Risks
Unsupported or malformed formats are emitted literally. The implementation asserts instead of truncating like standard `snprintf`, so callers must provide buffers large enough for worst-case output. It treats `%ll*` like `%l*` because selftests assume 64-bit builds.

## Test/build signals
Build coverage comes through guest utility users. Runtime failures appear as guest assertion exits if the output buffer is too small or invalid arguments are used.

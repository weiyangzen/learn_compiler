# Research: sources/linux/tools/testing/selftests/kvm/include/kvm_util_types.h

## Purpose
Provides small, common type definitions and a stable static assertion macro for KVM selftest headers.

## Important APIs/data structures
`kvm_static_assert()` wraps `_Static_assert` with optional-message behavior, `gpa_t` and `gva_t` are `u64` aliases for guest physical and virtual addresses, and `INVALID_GPA` is all bits set.

## Control flow
This header has no runtime flow; it standardizes compile-time checks and address type naming.

## Dependencies
Includes `linux/types.h` for `u64`.

## Integration points
Included by `kvm_util.h` and arch utility headers to avoid ambiguous integer types in address translation and ioctl helpers.

## Risks
Redefining assertion behavior incorrectly can create include-order-dependent builds. The address typedefs intentionally do not enforce units at compile time.

## Test/build signals
Compile-time static assertions in other headers depend on this macro accepting an optional message.

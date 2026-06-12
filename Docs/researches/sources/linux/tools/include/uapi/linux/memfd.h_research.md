# Research: sources/linux/tools/include/uapi/linux/memfd.h

## Purpose

`memfd.h` defines flags for the `memfd_create` syscall, including sealing, executability, and huge-page size selection.

## Important APIs and Data Structures

There are no structs. Important flags include `MFD_CLOEXEC`, `MFD_ALLOW_SEALING`, `MFD_HUGETLB`, `MFD_NOEXEC_SEAL`, and `MFD_EXEC`. Huge page constants map `MFD_HUGE_*` names to generic hugetlb encodings, with `MFD_HUGE_SHIFT` and `MFD_HUGE_MASK` exposing the encoded size field.

## Control Flow

Userspace passes a bitmask to `memfd_create`. The kernel creates an anonymous file descriptor with close-on-exec, sealability, executable policy, or hugetlb backing according to the selected flags.

## Dependencies

The header includes `<asm-generic/hugetlb_encode.h>` for hugepage shift, mask, and encoded size constants.

## Integration Points

It integrates anonymous file-backed memory with file sealing, executable memory policy, and hugetlb allocation. `kvm.h` guest memory fd features can be related conceptually, though this header only defines memfd flags.

## Risks

Executable flags are policy-sensitive and may be mutually constrained by kernel configuration or security policy. Huge page size constants only request encoded sizes; availability depends on configured huge pages.

## Test and Build Signals

Signals include `memfd_create` flag compilation, seal add/query tests, executable mapping policy checks, hugetlb memfd creation for available sizes, and failure behavior for unsupported sizes.

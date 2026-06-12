# Research: sources/linux/include/linux/bpfptr.h

## Purpose
This header defines `bpfptr_t`, a BPF-facing pointer wrapper that can refer to either kernel memory or userspace memory, and provides copy/string/duplication helpers that dispatch to the correct access primitive.

## Important APIs and Data Structures
- `typedef sockptr_t bpfptr_t` reuses the kernel/user tagged pointer abstraction.
- `bpfptr_is_kernel()` tests the address space tag.
- `KERNEL_BPFPTR()`, `USER_BPFPTR()`, and `make_bpfptr()` construct tagged pointers from kernel pointers, user pointers, or raw integer addresses plus an address-space flag.
- `bpfptr_is_null()` checks the tagged pointer's active address.
- `bpfptr_add()` advances the active pointer by an offset.
- `copy_from_bpfptr_offset()` copies from user memory with `copy_from_user()` or kernel memory with `copy_from_kernel_nofault()`.
- `copy_from_bpfptr()` is the zero-offset wrapper.
- `copy_to_bpfptr_offset()` delegates to `copy_to_sockptr_offset()`.
- `kvmemdup_bpfptr_noprof()` allocates kernel memory and copies from the pointer, returning `ERR_PTR(-ENOMEM)` or `ERR_PTR(-EFAULT)` on failure; `kvmemdup_bpfptr()` wraps it in allocation hooks.
- `strncpy_from_bpfptr()` dispatches to kernel nofault or user string copy.

## Control Flow
Callers construct a `bpfptr_t` at syscall or helper boundaries, then pass it to copy helpers. Each helper checks the `is_kernel` tag and uses nofault kernel access or user access as appropriate. Duplication allocates memory first, attempts the copy, and frees the allocation on copy failure.

## Dependencies
The header includes `linux/mm.h` and `linux/sockptr.h`. It uses user pointer conversion, nofault kernel copy, user copy, kvmalloc/kvfree, NUMA constants, and allocation hook macros.

## Integration Points
It integrates BPF syscall parsing and verifier interfaces that accept either userspace attributes or kernel-provided attributes. It is used by BPF core and verifier paths where the same logic must handle user and kernel callers.

## Risks
The address-space tag must match the actual pointer; a mismatched tag can cause failed copies or unsafe access attempts. `bpfptr_add()` mutates the pointer in place and relies on byte-addressable pointer arithmetic on the active member. Copy helpers return standard copy error conventions that callers must check. Allocation sizes for `kvmemdup_bpfptr()` must be validated by callers to avoid excessive memory use.

## Test/Build Signals
Signals include BPF syscall tests using user attributes, in-kernel callers using kernel attributes, fault-injection tests for bad user pointers and bad kernel nofault pointers, allocation failure tests, and string-copy boundary tests.

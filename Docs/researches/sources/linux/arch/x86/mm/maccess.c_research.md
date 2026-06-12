# Research: sources/linux/arch/x86/mm/maccess.c

## Purpose
Defines the x86 rule for whether `copy_from_kernel_nofault()`-style helpers may attempt to read a given source address without turning it into a regular fault-handling path.

## Important APIs/data structures
- `copy_from_kernel_nofault_allowed(const void *unsafe_src, size_t size)`: sole API in the file, with separate 64-bit and 32-bit implementations.

## Control flow
On x86-64, the helper rejects anything below `TASK_SIZE_MAX + PAGE_SIZE`, rejects the vsyscall page even though it lives above user task size, permits everything during very early boot before `x86_virt_bits` is initialized, and otherwise requires the address to be canonical under the current virtual-address width.

On 32-bit, the rule is simpler: addresses below `TASK_SIZE_MAX` are treated as userspace and rejected.

## Dependencies
- uaccess/kernel nofault infrastructure.
- x86 virtual-address rules via `boot_cpu_data.x86_virt_bits` and `__is_canonical_address()`.
- vsyscall address classification on x86-64.

## Integration points
- Used by nofault copy/read helpers, exception decoding, and any subsystem that wants safe best-effort reads from kernel addresses.
- Referenced indirectly by `fault.c` diagnostics when reading descriptor tables and other kernel structures without faulting recursively.

## Risks
- The early-boot canonical-address exception is intentional and narrow; changing it can break early exception decoding.
- The file encodes a security boundary between user and kernel address interpretation, including a special-case vsyscall exclusion.

## Test/build signals
- Build splits on `CONFIG_X86_64`.
- Runtime validation comes from nofault-copy users successfully reading valid kernel addresses while rejecting userspace/vsyscall inputs.

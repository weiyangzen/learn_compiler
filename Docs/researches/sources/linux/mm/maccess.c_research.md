# Research: sources/linux/mm/maccess.c

## Purpose

`maccess.c` provides nofault memory access helpers for safely copying to or from kernel and user addresses when taking a normal page fault is not acceptable. These APIs are used by debugging, tracing, probing, and other low-level paths that need best-effort reads or writes from potentially unsafe addresses without letting a fault escape into the caller's context.

## Important APIs And Data Structures

- `copy_from_kernel_nofault_allowed()` is a weak architecture/policy hook. The default allows all kernel-source ranges; architectures can override it to reject unsafe kernel regions.
- `copy_from_kernel_nofault()` copies from a kernel address to a kernel buffer using `__get_kernel_nofault()` with page faults disabled.
- `copy_to_kernel_nofault()` writes to a kernel address using `__put_kernel_nofault()` with page faults disabled.
- `strncpy_from_kernel_nofault()` copies a NUL-terminated string from an unsafe kernel address and always NUL-terminates the destination on success or failure.
- `copy_from_user_nofault()` and `copy_to_user_nofault()` perform inatomic user copies after access checks.
- `strncpy_from_user_nofault()` and `strnlen_user_nofault()` wrap user string helpers with page faults disabled.
- `__copy_overflow()` emits a warning for compile-time/object-size copy overflow detection.

## Control Flow

Kernel nofault copies compute an alignment mask when efficient unaligned access is not available. They reject disallowed source ranges through `copy_from_kernel_nofault_allowed()`, call `pagefault_disable()`, then copy in descending chunk sizes: 64-bit, 32-bit, 16-bit, and byte operations. If any nofault access jumps to the fault label, the function re-enables page faults and returns `-EFAULT`; otherwise it returns 0. Read-side copies also call `kmsan_check_memory()` so uninitialized kernel memory is not silently leaked.

Kernel nofault string copy handles nonpositive counts as an empty result, checks the source range against `copy_from_kernel_nofault_allowed()`, then reads byte by byte until NUL or `count` bytes. It NUL-terminates the previous byte on normal completion; on fault it re-enables page faults, sets `dst[0]` to NUL, and returns `-EFAULT`.

User nofault copies first validate the user range. `copy_from_user_nofault()` requires both `__access_ok()` and `nmi_uaccess_okay()` before calling `__copy_from_user_inatomic()`. `copy_to_user_nofault()` uses `access_ok()` before `__copy_to_user_inatomic()`. Any residual byte count is collapsed to `-EFAULT`.

User string helpers simply disable page faults around `strncpy_from_user()` or `strnlen_user()`. The string copy adjusts the success return to include the trailing NUL and clamps overly long strings to `count` while writing a terminating NUL at `dst[count - 1]`.

## Dependencies

The file depends on architecture nofault primitives from `asm/tlb.h` and uaccess primitives from `linux/uaccess.h`. It uses pagefault-disable state, access validation, KMSAN instrumentation, write instrumentation, and the exported symbol mechanism. Actual fault recovery is architecture supplied through `__get_kernel_nofault()` and `__put_kernel_nofault()`.

## Integration Points

- Kernel subsystems can call the exported `copy_from_kernel_nofault()`, `copy_from_user_nofault()`, and `copy_to_user_nofault()` for diagnostic or low-level reads/writes in contexts where faults must be contained.
- Architecture code can override `copy_from_kernel_nofault_allowed()` to enforce address-range restrictions.
- Sanitizers and instrumentation integrate through `kmsan_check_memory()` and `instrument_write()`.
- Fortified copy checks can route overflow detection to `__copy_overflow()`.

## Risks

- These helpers suppress faults only for the actual nofault access window. Callers must still supply valid destination buffers and correct sizes.
- `strncpy_from_kernel_nofault()` writes `dst[0]` on fault; callers must not pass a zero-sized destination because the function only handles `count <= 0` before entering the copy path.
- User accesses can still fail after a successful `access_ok()` because mappings can change concurrently; callers must treat `-EFAULT` as normal.
- Returning 0 from copy helpers means the requested copy completed, not that the source is semantically stable.
- Architecture override behavior can change which kernel ranges are readable, so portable callers should not assume every kernel pointer is allowed.

## Test And Build Signals

- Build signals include architecture support for nofault get/put helpers, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, KMSAN builds, and fortified copy warning paths.
- Unit-style tests should exercise aligned and unaligned sizes, zero-length copies, faulting kernel addresses, disallowed kernel ranges on architectures with an override, invalid user addresses, and user ranges that fault midway.
- String tests should verify success return values include NUL, long strings are clamped and NUL-terminated, nonpositive counts return 0, and fault paths terminate the destination as documented.

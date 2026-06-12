# Research: sources/linux/arch/parisc/lib/memcpy.c

## Purpose
- Wraps the assembly `pa_memcpy` routine in C helpers that set the correct PA-RISC space registers for kernel-to-user, user-to-kernel, and kernel-to-kernel copies.
- Exports the PA-RISC `memcpy` and raw user-copy entry points used by generic kernel code.

## Important APIs/Data Structures
- `raw_copy_to_user(void __user *dst, const void *src, unsigned long len)` sets kernel source space and user destination space, then delegates to `pa_memcpy`.
- `raw_copy_from_user(void *dst, const void __user *src, unsigned long len)` probes each user page with `prober_user()` before delegating the accessible prefix to `pa_memcpy`.
- `memcpy(void *dst, const void *src, size_t count)` sets both spaces to kernel and calls `pa_memcpy`.
- `copy_from_kernel_nofault_allowed()` is a small policy helper that rejects low addresses below `PAGE_SIZE`.
- `get_user_space()` and `get_kernel_space()` abstract the PA-RISC space identifiers loaded into `SR_TEMP1` and `SR_TEMP2`.

## Control Flow
- `raw_copy_to_user` is straight-line: load the temporary space registers, call `pa_memcpy`, and return its residual byte count.
- `raw_copy_from_user` walks page boundaries from `src` to `src + len`, stopping when `prober_user()` says a page is inaccessible. It then copies only the verified prefix and returns the inaccessible tail plus any `pa_memcpy` short copy.
- `memcpy` always uses kernel space on both ends and ignores the residual count because kernel-to-kernel copies are expected to succeed.
- `copy_from_kernel_nofault_allowed` currently only blocks near-null addresses, leaving a comment about whether I/O space should also be excluded.

## Dependencies
- Includes `<linux/module.h>`, `<linux/compiler.h>`, `<linux/uaccess.h>`, and `<linux/mm.h>`.
- Depends on PA-RISC register helpers `mfsp`, `mtsp`, `SR_USER`, `SR_KERNEL`, `SR_TEMP1`, and `SR_TEMP2`.
- Relies on the assembly `pa_memcpy` implementation and the architecture-specific `prober_user()` probe helper.

## Integration Points
- Exports `raw_copy_to_user`, `raw_copy_from_user`, and `memcpy` for the rest of the PA-RISC kernel.
- Supplies the architecture implementation behind generic uaccess helpers and any kernel code that links against `memcpy`.
- `copy_from_kernel_nofault_allowed` feeds the nofault-copy infrastructure used by safe probing paths elsewhere in the kernel.

## Risks
- Correctness depends on loading the right space registers before every `pa_memcpy` call; a mismatch would redirect the copy into the wrong address space.
- `raw_copy_from_user` only probes page starts, so subtle permission changes inside a page still rely on `pa_memcpy` fault recovery.
- The nofault-allow policy is intentionally minimal and may admit addresses that are unsafe in some PA-RISC-specific mapping configurations.

## Test/Build Signals
- Build signals are successful linkage against `pa_memcpy` and exported symbols for `raw_copy_to_user`, `raw_copy_from_user`, and `memcpy`.
- Runtime confirmation comes from working user copies, correct partial-copy residuals on bad addresses, and stable kernel `memcpy` behavior.
- Faults would appear as bad uaccess semantics, wrong residual lengths, or crashes when crossing inaccessible user pages.

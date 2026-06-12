# Research: sources/linux/arch/x86/lib/usercopy.c

## Purpose
Implements `copy_from_user_nmi()`, an x86 helper for copying user memory in contexts where normal page-fault handling is unsafe, especially NMI context.

## Important APIs/Data Structures
The public API is `copy_from_user_nmi(void *to, const void __user *from, unsigned long n)`, exported as GPL-only. It uses instrumentation hooks `instrument_copy_from_user_before/after()` and the raw copy primitive `raw_copy_from_user()`.

## Control Flow
The function first checks `__access_ok()` and `nmi_uaccess_okay()`. If access is allowed, it disables page faults, invokes the instrumentation hooks around `raw_copy_from_user()`, re-enables page faults, and returns the residual byte count like normal uaccess helpers.

## Dependencies
Depends on generic uaccess infrastructure, the x86 NMI user-access policy helper, instrumentation support, and page-fault suppression support from `<asm/tlbflush.h>`.

## Integration Points
This is the architecture hook for subsystems that need best-effort user copies in NMI/IRQ-safe paths. The surrounding comment makes its broader contract explicit: it is valid outside NMI too, but always operates in an atomic-fault style.

## Risks
The helper intentionally aborts on faults instead of resolving them, so partial copies are normal and must be handled by callers. Misuse in contexts where `nmi_uaccess_okay()` is false or where partial-copy semantics are ignored can surface as data truncation.

## Test/Build Signals
No dedicated tests are present. Build signals are the GPL export and the instrumentation callbacks, which imply interaction with generic usercopy tracing/sanitizer paths.

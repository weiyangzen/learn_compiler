# Research: sources/linux/arch/arm64/include/asm/uaccess.h

## Purpose
- Implements ARM64 user memory access primitives, including address-range validation, PAN or TTBR0 based privilege switching, exception-table backed load or store helpers, and inline copy or clear routines.
- This is one of the architecture headers that turns generic `get_user()`, `put_user()`, and `copy_*_user()` APIs into ARM64-specific fault-tolerant assembly.

## Important APIs/data structures
- `access_ok()` and `__access_ok()` validate user ranges and untag addresses when tagged-address ABI rules require it.
- `uaccess_disable_privileged()`, `uaccess_enable_privileged()`, `uaccess_ttbr0_disable()`, and `uaccess_ttbr0_enable()` manage PAN state, TTBR0 switching, and MTE tag check override.
- Macro families such as `__get_user`, `__put_user`, `raw_copy_from_user`, `raw_copy_to_user`, `unsafe_copy_to_user`, `clear_user`, and `copy_from_user_flushcache` define the exported access surface.

## Control flow
- Callers typically validate with `access_ok()` or `user_access_begin()`, then perform inline loads or stores that use `_ASM_EXTABLE_*` fixups to turn faults into `-EFAULT` or short copies.
- Privilege gating first disables MTE TCO and then prefers TTBR0 PAN switching when configured; otherwise it emits hardware PAN alternatives.
- Bulk copy and clear helpers expand to unsafe loops over the low-level assembly primitives, so the header encodes both access sequencing and fault recovery.

## Dependencies
- Pulls in ARM64 alternative patching, page-table constants, sysreg accessors, exception table helpers, MTE support, cpufeature checks, memory layout headers, and generic access validation helpers.
- Relies on thread flags, current task flags, and extable annotations defined elsewhere in the ARM64 core.

## Integration points
- Used pervasively by syscall code, signal handling, ptrace, compat emulation, and any kernel path that touches user pointers on ARM64.
- Integrates with MTE, tagged-address ABI, KASAN checks, and PAN mitigations, so changes here affect both security posture and ABI-visible fault behavior.

## Risks
- Incorrect PAN or TTBR0 sequencing can transiently expose kernel mappings during user access windows.
- Broken extable annotations or size dispatch in the macros can silently convert faults into data corruption, partial copies, or wrong return codes.
- Tagged-address handling is security-sensitive because skipping untagging or over-untagging changes which pointers pass `access_ok()`.

## Test/build signals
- Strong build signals come from widespread inclusion across ARM64 code and from config gates such as `CONFIG_ARM64_SW_TTBR0_PAN` and `CONFIG_ARM64_TAGGED_ADDR_ABI`.
- Runtime validation usually comes indirectly from usercopy, syscall, MTE, and fault-handling test coverage rather than a test local to this header.

# Research: sources/linux/arch/x86/lib/copy_mc.c

## Purpose
Implements machine-check-aware copy helpers that can recover from poisoned source reads or related fault scenarios while copying into kernel or user memory.

## Important APIs/Data Structures
- `enable_copy_mc_fragile()` toggles a static key when the platform requires the conservative copy path.
- `copy_mc_fragile_handle_tail()` probes one byte at a time to localize the remaining faulting tail.
- Public APIs are `copy_mc_to_kernel()` and `copy_mc_to_user()`.

## Control Flow
- With `CONFIG_X86_MCE`, the fragile static key chooses between byte-probing `copy_mc_fragile()` and the faster `copy_mc_enhanced_fast_string()` path.
- `copy_mc_to_kernel()` instruments the copy and returns uncopied byte count on fault; without ERMS or fragile mode it falls back to plain `memcpy`.
- `copy_mc_to_user()` similarly wraps user-access enable/disable and either uses machine-check-aware copying or `copy_user_generic`.

## Dependencies
- Includes jump labels, uaccess, export, instrumentation, string/types support, and `asm/mce.h`.
- Calls assembly routines from `copy_mc_64.S`.

## Integration Points
- Built when `CONFIG_ARCH_HAS_COPY_MC` is enabled.
- Exported `copy_mc_to_kernel()` is available to kernel users that need recoverable poisoned-memory reads.
- Shares usercopy instrumentation and SMAP/uaccess behavior with the broader user-access subsystem.

## Risks
- Correctness depends on subtle platform distinctions between poison-recoverable fast-string copies and cases that require the fragile byte path.
- User and kernel variants must preserve instrumentation and access-window semantics even on partial failures.
- Non-MCE builds intentionally degrade to simpler behavior, so callers must not assume detailed fault localization everywhere.

## Test/Build Signals
- Gated by `CONFIG_ARCH_HAS_COPY_MC` and partially by `CONFIG_X86_MCE`.
- Exported symbol linkage and machine-check recovery testing are the meaningful validation signals.

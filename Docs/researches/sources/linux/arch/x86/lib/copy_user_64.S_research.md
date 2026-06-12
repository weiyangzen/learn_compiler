# Research: sources/linux/arch/x86/lib/copy_user_64.S

## Purpose
Implements a 64-bit copy routine with user-access exception handling, structured so callers can be patched to inline `rep movs` on CPUs with FSRM/ERMS support.

## Important APIs/Data Structures
- Exports `rep_movs_alternative`.
- Uses `_ASM_EXTABLE_UA` fixups on load/store sites and `ALTERNATIVE` on `X86_FEATURE_ERMS`.
- Calling convention deliberately mirrors `rep movs`: `%rdi` destination, `%rsi` source, `%rcx` count, and leftover bytes returned in `%rcx`.

## Control Flow
- Small copies use byte or 8-byte loops with exception fixups that fall back to the byte tail.
- Larger copies either run `rep movsb` directly on ERMS systems or use a mixed strategy: align the destination, bulk copy with `rep movsq`, then finish in the tail path.
- On faults, fixups resume in a path that preserves the remaining-byte count.

## Dependencies
- Includes export/linkage/cfi/objtool support plus cpufeature, alternative, and asm helpers.
- Relies on x86 user-access exception table semantics.

## Integration Points
- Used by usercopy infrastructure as a fault-aware bulk copy helper.
- The patchable calling convention allows optimized call-site rewriting elsewhere in the x86 codebase.

## Risks
- Remaining-byte semantics must stay exact across all fixup branches or callers will mis-handle partial copies.
- CPU-feature-specific alternatives make behavior differ across machines in ways that need both functional and performance coverage.

## Test/Build Signals
- Built on 64-bit x86 and exported for use by library/usercopy code.
- Validation comes from usercopy fault tests and correct alternative patching on ERMS-capable systems.

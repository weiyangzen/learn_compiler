# Research: sources/linux/arch/x86/include/asm/vsyscall.h

## Purpose
This header defines the x86 kernel-side interface for legacy vsyscall mapping and emulation, including helpers to recognize the fixed vsyscall virtual address and optional handlers for emulated execution faults.

## Important APIs/data structures
- Under `CONFIG_X86_VSYSCALL_EMULATION`, the header exports `map_vsyscall()`, `set_vsyscall_pgtable_user_bits(pgd_t *root)`, `emulate_vsyscall_pf(...)`, and `emulate_vsyscall_gp(struct pt_regs *regs)`.
- Without emulation support, it provides inline no-op or `false`-returning stubs for the same entry points.
- `is_vsyscall_vaddr(unsigned long vaddr)` checks whether an address lies on the legacy vsyscall page by comparing `(vaddr & PAGE_MASK)` against `VSYSCALL_ADDR`.

## Control flow
At boot or mm setup time, code can call `map_vsyscall()` and set page-table user bits when emulation is enabled. At runtime, instruction-fetch page faults or general-protection faults on the vsyscall page may be routed into the emulation helpers, which report whether they handled the access. Callers can also cheaply prefilter addresses with `is_vsyscall_vaddr()`. In non-emulation builds, all of this compiles down to inert stubs.

## Dependencies
- Includes `linux/seqlock.h`, the UAPI vsyscall definitions, and x86 page-type helpers.
- Depends on `CONFIG_X86_VSYSCALL_EMULATION`, `pgd_t`, `struct pt_regs`, `PAGE_MASK`, and `VSYSCALL_ADDR`.

## Integration points
- Memory-management setup code integrates with mapping and page-table helper functions.
- Fault handlers integrate with `emulate_vsyscall_pf()` and `emulate_vsyscall_gp()` to preserve compatibility for legacy user-space binaries.
- Address-validation logic can use `is_vsyscall_vaddr()` before invoking heavier emulation logic.

## Risks
- Vsyscall support is legacy compatibility code in a sensitive address-space region. Incorrect address checks or emulation decisions could expose crashes or security issues.
- The stubbed disabled path means code must not assume emulation is always present.
- The page is described as user-accessible within the kernel address range, which makes correct permission handling especially important.

## Test/build signals
- Build signal: both emulation-enabled and disabled configurations must compile due to the alternate prototypes and stubs.
- Runtime signal: legacy binaries using vsyscall should either execute correctly through emulation or cleanly fault according to the kernel configuration.
- Fault-path signal: page-fault and GP handlers should see consistent handled/not-handled returns from the emulation helpers.

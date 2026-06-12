# Research: sources/linux/arch/powerpc/include/asm/kup.h

## Purpose
Defines the common PowerPC KUAP/KUEP interface used to control kernel/user access protections across multiple MMU families. It centralizes the high-level API and delegates machine-specific behavior to included subheaders.

## Important APIs/Data Structures
The public surface includes `setup_kup()`, `setup_kuep()`, `setup_kuap()`, `bad_kuap_fault()`, `kuap_lock()`, `kuap_save_and_lock()`, `kuap_kernel_restore()`, `allow_user_access()`, `prevent_user_access()`, `prevent_user_access_return()`, and `restore_user_access()`. It also exports policy booleans `disable_kuep` and `disable_kuap` plus direction flags `KUAP_READ`, `KUAP_WRITE`, and `KUAP_READ_WRITE`.

## Control Flow
Compile-time control flow selects one backend from Book3S 64-bit, 8xx nohash, BookE, or Book3S 32-bit implementations. Runtime helpers first gate on `kuap_is_disabled()` and then either call backend hooks such as `__kuap_save_and_lock` or fall back to empty stubs.

## Dependencies
Dependencies are layered: machine-specific KUAP backends, `linux/pgtable.h`, `pt_regs`, and MMU feature detection through `mmu_has_feature(MMU_FTR_KUAP)`. The assembler path also exposes a `kuap_check_amr` macro stub when KUAP is absent.

## Integration Points
The header is the main integration point between generic user-access sites and architecture-specific access-control state. It also sits on the fault path by exposing `bad_kuap_fault()` for exception handlers.

## Risks
Risk comes from subtle differences between backends and from the fact that many helpers silently degenerate to no-ops under some configs. A caller that assumes locking or restore semantics without understanding `kuap_is_disabled()` can accidentally ship a configuration-specific bug.

## Test/Build Signals
Build signals depend on matrix coverage across `CONFIG_PPC_KUAP`, `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_8xx`, `CONFIG_BOOKE`, and debug mode. Runtime signals include user-copy fault tests, KUAP debug assertions, and successful boot on both KUAP-enabled and KUAP-disabled kernels.

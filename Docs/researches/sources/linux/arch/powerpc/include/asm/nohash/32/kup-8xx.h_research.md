# Research: sources/linux/arch/powerpc/include/asm/nohash/32/kup-8xx.h

## Purpose
Implements the 8xx-specific KUAP backend selected by the generic `kup.h` front-end. It manipulates the `MD_AP` SPR to save, lock, temporarily open, and restore user-access permissions on 8xx nohash systems.

## Important APIs/Data Structures
Important helpers are `__kuap_save_and_lock()`, `kuap_user_restore()`, `__kuap_kernel_restore()`, `__kuap_get_and_assert_locked()` in debug builds, `uaccess_begin_8xx()`, `uaccess_end_8xx()`, `allow_user_access()`, `prevent_user_access()`, `prevent_user_access_return()`, `restore_user_access()`, and `__bad_kuap_fault()`.

## Control Flow
Runtime flow is SPR-based: save current `MD_AP`, lock it to `MD_APG_KUAP`, temporarily reopen access with `MD_APG_INIT` around user copies, then restore or validate the value on return. The implementation is only present when `CONFIG_PPC_KUAP` is enabled and only for C, not assembler, inclusion.

## Dependencies
Dependencies include bug/MMU headers, `asm/reg.h`, MMU feature fixup macros, and the generic `pt_regs` field `regs->kuap`. The inline assembly paths also assume the `MMU_FTR_KUAP` feature gate controls whether the SPR writes execute.

## Integration Points
This file integrates directly with generic KUAP helpers from `kup.h` and with exception/fault handling through `__bad_kuap_fault()`.

## Risks
Risk is significant because it manipulates processor access-control state directly. The restore helper currently ignores its explicit `kuap` argument and restores from `regs->kuap`, which is correct only if callers maintain that invariant. Any mismatch between saved register state and live `MD_AP` state will produce hard-to-debug protection faults.

## Test/Build Signals
Build signals should include PPC 8xx with KUAP and KUAP debug enabled. Runtime validation should exercise user-copy open/close sequences, fault classification, and the debug lock assertion path.

# Research: sources/linux/arch/x86/kernel/shstk.c

## Purpose
Implements x86 userspace shadow stack support for Intel CET. It manages shadow-stack mappings, per-thread feature state, signal-frame integration, WRSS toggling, and user-facing control surfaces such as `map_shadow_stack` and `arch_prctl` operations.

## Important APIs and Data Structures
- `current->thread.features`, `features_locked`, and `thread.shstk` are the central per-thread state holders.
- `shstk_setup()`, `shstk_disable()`, `wrss_control()`, and `shstk_prctl()` implement enable/disable policy.
- `alloc_shstk()`, `unmap_shadow_stack()`, and `map_shadow_stack` syscall manage VM-backed shadow stacks.
- `setup_signal_shadow_stack()` and `restore_signal_shadow_stack()` integrate CET with signal delivery.
- Uses CET MSRs `MSR_IA32_PL3_SSP` and `MSR_IA32_U_CET`.

## Control Flow
Feature enablement starts in `shstk_prctl()`: it enforces locking rules, same-task restrictions, and one-feature-at-a-time changes, then dispatches to `shstk_setup()` or `wrss_control()`. `shstk_setup()` allocates a shadow stack, programs the PL3 SSP and CET enable bits, and records the mapping. Fork/clone paths use `shstk_alloc_thread_stack()` and `shstk_free()` to decide whether stacks are shared, copied, or owned. Signal delivery pushes a marked token plus the restorer address onto the shadow stack, and sigreturn pops and validates that token against a live `VM_SHADOW_STACK` VMA before restoring the saved SSP. The dedicated syscall `map_shadow_stack()` exposes explicit mapping creation with size, address, and restore-token validation.

## Dependencies
Relies on x86 CET hardware feature checks, FPU register locking helpers, user access helpers, mm/vma lookup, and shadow-stack-specific VM support (`vm_mmap_shadow_stack`). It also depends on the signal subsystem for restorer addresses and frame setup.

## Integration Points
Closely integrated with `signal.c` and `signal_64.c`/`signal_32.c` through signal frame setup and restore. Thread creation and exit paths consume the allocation/free helpers. The `arch_prctl` handling elsewhere reaches `shstk_prctl()`.

## Risks
This code straddles MM, signal ABI, and hardware MSR state, so ordering bugs can corrupt control-flow integrity or strand the thread with an invalid SSP. Token validation is intentionally strict because malformed data must not be accepted as a return chain. Error handling around `vm_munmap()` and dying tasks also shows that cleanup is best-effort in some fatal paths.

## Test/Build Signals
Runtime signals include CET-enabled process startup, successful signal delivery/return under shadow stacks, and expected failures for invalid `arch_prctl` or `map_shadow_stack` inputs. Build coverage depends on `X86_FEATURE_USER_SHSTK` support and the surrounding CET configuration.

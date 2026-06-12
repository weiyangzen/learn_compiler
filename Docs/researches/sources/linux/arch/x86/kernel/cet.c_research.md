# Research: sources/linux/arch/x86/kernel/cet.c

## Purpose
This file handles x86 Control-flow Enforcement Technology (CET) control-protection faults, especially Indirect Branch Tracking (IBT) and user shadow-stack related `#CP` exceptions. It decodes error codes, logs/report faults, manages special handling for IBT selftests, and exposes the `ibt=` boot parameter policy.

## Important APIs/Data Structures
- `enum cp_error_code` and `cp_err[]`: decode control-protection exception reasons.
- `cp_err_string()`: maps error codes to printable names.
- Fault handlers: `do_unexpected_cp()`, `do_user_cp_fault()`, `do_kernel_cp_fault()`.
- `ibt_clear_fred_wfe()`: clears FRED-saved WFE state after deliberate missing-ENDBR faults.
- `ibt_setup()`: parses `ibt=off` or `ibt=warn`.
- `DEFINE_IDTENTRY_ERRORCODE(exc_control_protection)`: top-level IDT/FRED exception entry point.

## Control Flow
When a `#CP` exception occurs, `exc_control_protection` dispatches based on privilege level and enabled CPU features. User-mode faults go to `do_user_cp_fault()` only when `X86_FEATURE_USER_SHSTK` is active; that path captures PL3 SSP, records trap metadata in `current->thread`, rate-limits log messages for unhandled `SIGSEGV`, and forces `SIGSEGV` with `SEGV_CPERR`.

Kernel-mode faults go to `do_kernel_cp_fault()` when `X86_FEATURE_IBT` is active. Only missing-ENDBR faults are handled as expected IBT failures. A dedicated selftest target `ibt_selftest_noendbr` is converted into a nonfatal return by clearing `%ax` and the saved FRED WFE bit. Ordinary missing-ENDBR faults log the failing symbol and either warn or `BUG()` depending on the `ibt_fatal` policy. Any mismatched feature/fault combination falls back to `do_unexpected_cp()`.

## Dependencies
- x86 trap/IDT infrastructure and `DEFINE_IDTENTRY_ERRORCODE`.
- MSR access for user shadow-stack SSP reads.
- Signal delivery, trap bookkeeping, ratelimit infrastructure, and architecture bug/selftest symbols.

## Integration Points
- Sits directly on the x86 exception path for `X86_TRAP_CP`.
- Interacts with user signal handling by forcing `SIGSEGV` on CET violations.
- Uses the `ibt=` kernel command-line parameter to adjust fatality or disable the CPU feature bit.

## Risks
- This is trap-path code; mistakes affect kernel exception handling directly.
- The FRED-specific WFE clearing logic is subtle but necessary to prevent endless repeated #CP loops during deliberate IBT selftests.
- Disabling IBT with `ibt=off` alters system hardening, while `ibt=warn` trades safety for survivability after kernel ENDBR violations.

## Test/Build Signals
- Build signal is successful linkage with the x86 trap infrastructure and optional selftest symbol.
- Runtime signals include expected warning/emergency logs for handled faults and correct selftest completion without a fault loop.
- Practical validation requires CET-capable hardware or an environment emulating CET fault behavior.

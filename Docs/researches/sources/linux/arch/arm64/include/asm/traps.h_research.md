# Research: sources/linux/arch/arm64/include/asm/traps.h

## Purpose
This header defines arm64 trap/SError helper interfaces and a handful of inline decoders used by exception handlers.

## Important APIs/data structures
Important declarations include fault-to-signal helpers such as `force_signal_inject()`, `arm64_notify_segfault()`, `arm64_force_sig_fault()`, `arm64_force_sig_fault_pkey()`, `arm64_force_sig_mceerr()`, and `arm64_force_sig_ptrace_errno_trap()`, plus breakpoint handlers like `bug_brk_handler()`, `kasan_brk_handler()`, and `ubsan_brk_handler()`. Inline helpers include `try_emulate_armv8_deprecated()`, `__in_irqentry_text()`, `in_entry_text()`, `arm64_is_ras_serror()`, `arm64_ras_serror_get_severity()`, and `arm64_mops_reset_regs()`.

## Control flow
The notable inline logic is in the RAS SError helpers and the MOPS restart helper. `arm64_is_ras_serror()` first asserts the context is not preemptible, then interprets `ESR_ELx_IDS` and `ARM64_HAS_RAS_EXTN` to distinguish true RAS syndromes from non-RAS encodings. `arm64_ras_serror_get_severity()` only trusts `AET` when the ESR actually represents a RAS SError with `FSC_SERROR`. `arm64_mops_reset_regs()` decodes the MOPS ISS bits and rewinds destination/source/size registers differently for set vs copy instructions and option-A vs option-B state before adjusting the PC by 4 or 8 bytes depending on whether the fault arose from an epilogue.

## Dependencies
It depends on `asm/esr.h`, `asm/ptrace.h`, and `asm/sections.h`, plus optional deprecated-instruction emulation support under `CONFIG_ARMV8_DEPRECATED`.

## Integration points
Low-level exception handlers, signal-delivery code, BRK handlers, RAS/SError handling, and MOPS fault recovery all depend on this header. The entry-text range helpers use linker symbols from `asm/sections.h`.

## Risks
Trap handling is security- and stability-critical. The RAS SError decoding rules are subtle because the same ESR bit position means different things depending on CPU capabilities. The MOPS register-reset logic is intricate and easy to break, which would make fault restart or emulation incorrect.

## Test/build signals
The header includes a `WARN_ON(preemptible())` in `arm64_is_ras_serror()`, providing one local sanity check. Broader validation comes from exception-handler tests, BRK/KASAN/UBSAN handling, RAS error injection, and MOPS fault restart scenarios.

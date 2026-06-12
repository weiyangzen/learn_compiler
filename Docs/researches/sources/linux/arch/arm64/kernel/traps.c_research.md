# Research: sources/linux/arch/arm64/kernel/traps.c

## Purpose
- Handles arm64 synchronous fault and trap reporting, signal injection, selected instruction emulation hooks, and fatal kernel exception paths.
- Contains both generic die/oops plumbing and arm64-specific user/kernel trap behaviors.

## Important APIs/Data Structures
- `die`, `arm64_notify_die`, `arm64_notify_segfault`, and `force_signal_inject` are the main reporting and signal entry points.
- `do_el0_undef`, `do_el1_undef`, `do_el0_sys`, `do_el0_cp15`, `do_serror`, and BTI/GCS/FPAC/MOPS handlers cover major exception classes.
- `aarch32_opcode_cond_checks[]` supports AArch32 condition evaluation.
- `sys64_hooks`, `cp15_32_hooks`, and `cp15_64_hooks` map trapped system-register accesses to emulation handlers.
- Break handlers `bug_brk_handler`, `cfi_brk_handler`, `kasan_brk_handler`, and `ubsan_brk_handler` support debug and sanitizer traps.

## Control Flow
- User-mode faults route through `arm64_notify_die`, which stores fault metadata in `current->thread` and sends a signal instead of crashing the kernel.
- Kernel-mode faults route through `die`, which serializes oops handling, prints registers/module state, optionally triggers crash kexec, and panics based on context/policy.
- Undefined-instruction handling first checks AArch32 breakpoint emulation, then reads the user instruction and tries architectural emulators before delivering `SIGILL`.
- Trapped sysreg and cache-maintenance accesses are decoded by ESR fields and either emulated, converted into page faults, or rejected as illegal instructions.
- SError handling distinguishes fatal RAS conditions from recoverable cases and escalates to panic when required.

## Dependencies
- Depends on ESR/sysreg decoding, signal and oops infrastructure, EFI exception fixups, emulation helpers, KASAN/UBSAN/CFI hooks, breakpoint infrastructure, and stack/debug utilities.

## Integration Points
- Central exception policy layer between low-level vector entry code and generic Linux signal/crash behavior.
- Instruction emulation paths integrate with feature exposure policy, errata workarounds, and compat AArch32 execution support.
- Sanitizer and bug trap hooks feed into broader kernel debugging infrastructure.

## Risks
- This file mixes fatal kernel paths and user recoverable paths; wrong mode checks can turn a userspace bug into a kernel panic or vice versa.
- ESR decoding and instruction skipping are architecture-precise operations; a bad size or wrong IT-state/BTYPE update can destabilize resumed execution.
- Emulation of privileged accesses changes userspace-visible behavior and must stay aligned with capability advertisement.

## Test/Build Signals
- The large set of named exception handlers maps cleanly onto vector-table events for debugging.
- Ratelimited signal logging via `show_unhandled_signals` gives controlled diagnostics for user faults.
- Numerous `CONFIG_COMPAT`, EFI, KASAN, UBSAN, and CFI branches indicate wide feature-matrix coverage requirements.

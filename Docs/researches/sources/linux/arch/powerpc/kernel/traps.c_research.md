# Research: sources/linux/arch/powerpc/kernel/traps.c

## Purpose
This file is the central PowerPC exception and trap handler implementation. It translates hardware exception state into kernel recovery, signal delivery, debugger hooks, emulation, or fatal termination paths for program checks, machine checks, debug events, facility-unavailable traps, alignment faults, and related exceptional conditions.

## Important APIs/Data Structures
- `struct pt_regs` is the core register snapshot passed through nearly every handler.
- Global debugger hooks such as `__debugger`, `__debugger_bpt`, `__debugger_sstep`, and `__debugger_fault_handler` provide optional integration with low-level debuggers and kexec/crash flows.
- `die()`, `die_mce()`, `oops_begin()`, and `oops_end()` implement fatal reporting and serialization around nested oopses.
- Emulation helpers include `emulate_instruction()`, `emulate_string_inst()`, `emulate_isel()`, `emulate_popcntb_inst()`, `emulate_math()`, and `emulate_altivec()` integration.
- `ppc_emulated` and `ppc_warn_emulated_print()` expose emulation statistics and optional warnings through debugfs.

## Control Flow
Handlers entered from assembly wrappers classify the trap by exception type and machine state. Common fatal paths use `die()` after printing, tainting, and coordinating nested failures. Recoverable paths first consult debugger hooks and architecture-specific recovery helpers, then attempt instruction or facility emulation, then deliver a signal to user space, and finally fall back to a kernel fatal path if the exception happened in privileged context or with unrecoverable state. Program-check handling is especially layered: it checks trap reason bits, transactional-memory corner cases, optional emulation, and then maps the remainder to `SIGILL`, `SIGFPE`, `SIGSEGV`, or `SIGTRAP`.

## Dependencies
- Linux exception/reporting infrastructure: `notify_die()`, `print_modules()`, `kmsg_dump()`, `console_flush_on_panic()`, debugfs, tainting, and signal helpers.
- Architecture helpers from `asm/*`: register manipulation, TM/VSX/Altivec state management, machine check callbacks, debug register handling, disassembly support, and low-level interrupt classification.
- Optional subsystems gated by config: PMAC backlight, fadump, kexec/crash, SPE math emulation, VSX/TM handling, kprobes, and perf.

## Integration Points
- Called by low-level interrupt entry code for most synchronous and asynchronous PowerPC exceptions.
- Feeds crash/kdump logic through `die_will_crash()`, exported debugger hooks, and unrecoverable exception handling.
- Cooperates with user-visible ABI behavior by mapping trap reasons to standard Unix signals and by emulating instructions the CPU/kernel combination cannot execute directly.
- Publishes emulated-instruction counters under `debugfs` when `CONFIG_PPC_EMULATED_STATS` is enabled.

## Risks
- This file is highly sensitive to exact MSR/ESR reason-bit decoding; a mismatch can mis-signal user space or panic the kernel incorrectly.
- Recovery and emulation paths touch lazy FP/VMX/VSX/TM state and must preserve architectural state precisely.
- Nested oops and NMI-like paths are deliberately minimal; adding blocking work or lock-heavy code can deadlock the machine during failure.
- Many paths are config- and platform-specific, so seemingly local changes can silently affect BookE, Book3S, 32-bit, 64-bit, or transactional-memory behavior differently.

## Test/Build Signals
- Built as part of `arch/powerpc/kernel`; many functions are referenced by assembly interrupt vectors and therefore must retain exact symbol names and calling conventions.
- Presence of `DEFINE_INTERRUPT_HANDLER*`, `EXPORT_SYMBOL()`, `device_initcall()`, and debugfs setup indicates runtime integration rather than standalone tests.
- Effective validation is mostly boot/runtime oriented: exception injection, user-space signal tests, debugger interaction, perf/debug register use, and crash-path exercises across multiple PowerPC subarchitectures.

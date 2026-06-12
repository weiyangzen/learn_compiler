# Research: sources/linux/arch/arm/include/asm/kprobes.h

## Purpose
Defines the ARM-facing interface used by the kprobes subsystem in low-level execution paths.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `arch_remove_kprobe`, `kprobe_fault_handler`.
- Important data structures include structs `kprobe`, `prev_kprobe`, `kprobe_ctlblk`, `arch_optimized_insn`.
- Notable macros or constants include `_ARM_KPROBES_H`, `__ARCH_WANT_KPROBES_INSN_SLOT`, `MAX_INSN_SIZE`, `flush_insn_slot`, `kretprobe_blacklist_size`, `arch_specific_insn`, `MAX_OPTIMIZED_LENGTH`, `MAX_OPTINSN_SIZE`, and 2 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_KPROBES`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `arch_remove_kprobe`, `kprobe_fault_handler` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `asm-generic/kprobes.h`, `linux/types.h`, `linux/ptrace.h`, `linux/notifier.h`, `asm/probes.h`.
- Struct-level dependencies visible here include `kprobe`, `prev_kprobe`, `kprobe_ctlblk`, `arch_optimized_insn`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_KPROBES`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `arch_remove_kprobe`, `kprobe_fault_handler`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `_ARM_KPROBES_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.

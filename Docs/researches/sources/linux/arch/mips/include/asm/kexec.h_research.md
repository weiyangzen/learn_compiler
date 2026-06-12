# Research: sources/linux/arch/mips/include/asm/kexec.h

## Purpose
kexec.h for kexec. It captures ABI rules that the loader, core-dump code, and toolchain-facing logic must agree on.

## Important APIs/Data Structures
Key structs include `struct pt_regs`, `struct kimage`. Exported entry points include `crash_setup_regs()`, `default_machine_crash_shutdown()`, `kexec_nonboot_cpu_jump()`, `kexec_reboot()`. The macro surface is anchored by `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `MAX_NOTE_BYTES`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `crash_setup_regs()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `asm/stacktrace.h`. Compile-time variation is controlled by `CONFIG_KEXEC_CORE`, `CONFIG_SMP`.

## Integration Points
ELF loading, compat handling, and core-dump code must stay consistent with these ABI definitions.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 51 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.

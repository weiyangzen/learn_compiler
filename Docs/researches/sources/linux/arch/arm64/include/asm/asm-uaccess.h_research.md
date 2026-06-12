# Research: sources/linux/arch/arm64/include/asm/asm-uaccess.h

## Purpose
This header defines arm64 assembly helpers for fault-tolerant user memory access. It covers TTBR0-based PAN emulation, exception-table-annotated load/store helpers, and convenience wrappers for emitting faultable unprivileged accesses.

## Important APIs/Data Structures
- PAN-related macros include `__uaccess_ttbr0_disable`, `__uaccess_ttbr0_enable`, `uaccess_ttbr0_disable`, and `uaccess_ttbr0_enable`.
- Fault-annotation helpers are `USER`, `USER_CPY`, `user_ldp`, `user_stp`, and `user_ldst`.
- The helpers rely on exception-table emitters from `asm-extable.h`.

## Control Flow
- When `CONFIG_ARM64_SW_TTBR0_PAN` is enabled and hardware PAN is absent, the enable/disable macros temporarily switch TTBR0_EL1 and the active ASID while interrupts are masked to avoid preemption races.
- `USER` and `USER_CPY` wrap a single instruction and emit matching exception-table entries pointing at the caller's fixup label.
- The pair helpers expand into multiple faultable instructions plus explicit exception entries for each one because unprivileged pair/post-increment forms do not exist architecturally.

## Dependencies
- Includes alternative macros, exception-table helpers, assembler helpers, page-table definitions, MMU definitions, and sysreg definitions.
- Depends on `ARM64_HAS_PAN` capability patching through the alternative framework.

## Integration Points
- Used by low-level copy_to/from_user and related assembly uaccess routines.
- Encodes the arm64-specific interaction between software PAN emulation and fault recovery metadata.

## Risks
- User-access helpers are security-critical; mistakes can leave user mappings enabled too long or recover incorrectly from faults.
- The TTBR0 switching path must avoid preemption and preserve ASID state exactly.
- The macros assume the caller provides correct fixup labels and scratch registers.

## Test/Build Signals
- Build-time validation comes from widespread inclusion in arm64 uaccess assembly.
- Runtime validation includes successful user copy fault recovery and correct PAN behavior on systems with and without hardware PAN.

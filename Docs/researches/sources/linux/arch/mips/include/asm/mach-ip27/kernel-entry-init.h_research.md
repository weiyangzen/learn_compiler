# Research: sources/linux/arch/mips/include/asm/mach-ip27/kernel-entry-init.h

## Purpose
Defines early boot or exception-entry assembly macros for this MIPS machine family. The header shapes pre-C runtime state such as CP0 configuration, segment setup, cache state, SMP slave entry, or kexec handoff.

## Important APIs/Data Structures
Key structures: `struct lh`.
Representative macros/constants: `__ASM_MACH_IP27_KERNEL_ENTRY_H`, `PAGE_GLOBAL`, `PAGE_VALID`, `PAGE_DIRTY`, `CACHE_CACHABLE_COW`.
Direct dependencies pulled in by the header: `asm/sn/addrs.h`, `asm/sn/agent.h`, `asm/sn/klkernvars.h`.

## Control Flow
Control flow is encoded as assembler macros rather than C functions. Callers expand `kernel_entry_setup` and related macros during low-level entry paths; the macro body then branches on CPU revision, configuration bits, or SMP role before transferring control to the generic kernel entry code.

## Dependencies
Depends on low-level assembler context and CP0/register definitions pulled in by the includes or assumed by the entry assembly files that include this header.

## Integration Points
Integration happens from architecture startup assembly, SMP bring-up paths, and machine-specific early boot code. The contract is compile-time inclusion plus correct symbol names expected by surrounding entry code.

## Risks
Any mismatch between these macros and the actual CPU revision or boot protocol can fail before diagnostics are available. Changes are high-risk because they affect earliest boot, secondary CPU bring-up, and relocatable or EVA-specific paths.

## Test/Build Signals
Build signal is successful assembly of the machine entry objects under the relevant `CONFIG_*` options. Runtime signal is successful boot on the corresponding platform, including SMP startup where present.

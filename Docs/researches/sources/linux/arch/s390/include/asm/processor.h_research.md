# Research: sources/linux/arch/s390/include/asm/processor.h

## Purpose

Collects core s390 CPU and thread metadata declarations, low-level per-CPU helpers, restart flags, and architecture-specific processor interfaces.

## Important APIs/Data Structures

- Primary data structures: `struct pcpu`, `struct thread_struct`.
- Key macros/constants: `__ASM_S390_PROCESSOR_H`, `CIF_NOHZ_DELAY`, `CIF_ENABLED_WAIT`, `CIF_MCCK_GUEST`, `CIF_DEDICATED_CPU`, `_CIF_NOHZ_DELAY`, `_CIF_ENABLED_WAIT`, `_CIF_MCCK_GUEST`, ....
- Callable helpers or declarations: `s390_adjust_jiffies`, `s390_update_cpu_mhz`, `cpu_detect_mhz_feature`, `execve_tail`, `vdso_text_size`, `vdso_size`, ....
- Direct dependencies pulled into the interface: `<linux/bits.h>`, `<linux/cpumask.h>`, `<linux/linkage.h>`, `<linux/irqflags.h>`, `<linux/instruction_pointer.h>`, `<linux/bitops.h>`, ....

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/bits.h>`, `<linux/cpumask.h>`, `<linux/linkage.h>`, `<linux/irqflags.h>`, `<linux/instruction_pointer.h>`, `<linux/bitops.h>`, `<asm/fpu-types.h>`, `<asm/cpu.h>`, ... for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 422 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.

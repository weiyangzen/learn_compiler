# Research: sources/linux/arch/s390/include/asm/smp.h

## Purpose

Declares s390 SMP bring-up, IPI, stop, dump, and CPU-address translation helpers built around lowcore and SIGP state.

## Important APIs/Data Structures

- Key macros/constants: `__ASM_SMP_H`, `arch_scale_cpu_capacity`.
- Callable helpers or declarations: `__cpu_up`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `smp_call_ipl_cpu`, `smp_emergency_stop`, `smp_find_processor_id`, ....
- Direct dependencies pulled into the interface: `<asm/processor.h>`, `<asm/lowcore.h>`, `<asm/machine.h>`, `<asm/sigp.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<asm/processor.h>`, `<asm/lowcore.h>`, `<asm/machine.h>`, `<asm/sigp.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 90 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.

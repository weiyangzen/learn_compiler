# Research: sources/linux/arch/loongarch/include/asm/uprobes.h

## Purpose
Declares LoongArch user-probe execution support, including software single-step/trap handling assumptions for uprobes.

## Important APIs/Data Structures
Key types: `arch_uprobe`, `arch_uprobe_task`, `pt_regs`. Notable macros/constants: `__ASM_LOONGARCH_UPROBES_H`, `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`, `UPROBE_XOLBP_INSN`. Key entry points: `uprobe_breakpoint_handler`, `uprobe_singlestep_handler`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `uprobe_breakpoint_handler`, `uprobe_singlestep_handler`. Behavior changes materially under configuration guards such as `CONFIG_UPROBES`.

## Dependencies
Direct dependencies visible in this file include `asm/inst.h`. Important configuration gates are `CONFIG_UPROBES`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_UPROBES`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.

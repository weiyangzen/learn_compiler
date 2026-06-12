# Research: sources/linux/arch/parisc/kernel/unaligned.c

## Purpose
Decodes and emulates many PARISC unaligned load/store instructions in software, then advances or signals the faulting context.

## Important APIs/Data Structures
- Functions: `emulate_ldh()`, `ASM_EXCEPTIONTABLE_ENTRY_EFAULT()`, `emulate_ldw()`, `emulate_ldd()`, `emulate_sth()`, `emulate_stw()`, `emulate_std()`, `handle_unaligned()`, `__ratelimit()`, `check_unaligned()`.
- Notable macros/constants: `DPRINTF`, `RFMT`, `OPCODE1`, `OPCODE2`, `OPCODE3`, `OPCODE4`, `OPCODE1_MASK`, `OPCODE2_MASK`, `OPCODE3_MASK`, `OPCODE4_MASK`, `OPCODE_LDH_I`, `OPCODE_LDW_I`.

## Control Flow
The file defines opcode masks first, then `check_unaligned()` classifies traps and `handle_unaligned()` decodes the faulting instruction, computes effective addresses, invokes the matching emulation helper, and either advances the queue or reports failure.

## Dependencies
- Direct header dependencies include `<linux/sched/signal.h>`, `<linux/signal.h>`, `<linux/ratelimit.h>`, `<linux/uaccess.h>`, `<linux/sysctl.h>`, `<linux/unaligned.h>`, `<linux/perf_event.h>`, `<asm/hardirq.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Dense opcode decoding means small bitfield mistakes can become silent data corruption.
- The emulation path mixes user access faults, FP state handling, and signal/perf reporting.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `DPRINTF`, `RFMT`, `OPCODE1`, `OPCODE2`, `OPCODE3`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.

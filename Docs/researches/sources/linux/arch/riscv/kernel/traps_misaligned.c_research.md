# Research: sources/linux/arch/riscv/kernel/traps_misaligned.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/traps_misaligned.c`, centered on `set_f32_rd` and the related helpers in the same translation unit.

## Important APIs/Data Structures
Top-level routines include `set_f32_rd`, `set_f64_rd`, `get_f64_rs`, `get_f64_rs`, `get_f32_rs`, `set_f32_rd`, `set_f64_rd`, `get_f64_rs`. Important type declarations include `struct pt_regs *regs)`; `struct pt_regs *regs)`; `struct pt_regs *regs)`; `struct pt_regs *regs)`; `struct pt_regs *regs)`; `union reg_data {`. Exported symbols include `misaligned_traps_can_delegate`.

## Control Flow
Top-level flow is organized around `set_f32_rd`, `set_f64_rd`, `get_f64_rs`, with the remaining helpers covering subordinate paths and validation steps. Per-CPU or table iteration is used to aggregate state before exposing a single architecture-visible result. User-context paths validate and stage data before writing back into live task or register state. Trap and exception wrappers preserve entry/exit invariants around the main body.

## Dependencies
Primary headers: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/mm.h>`, `<linux/module.h>`, `<linux/perf_event.h>`, `<linux/irq.h>`, `<linux/stringify.h>`, `<asm/processor.h>`, `<asm/ptrace.h>`, `<asm/csr.h>`, ....

## Integration Points
Exports symbols for wider kernel use: `misaligned_traps_can_delegate`.

## Risks
User memory marshaling is a key risk area; layout drift or partial-copy handling bugs can corrupt architectural state or return the wrong fault mode. The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.

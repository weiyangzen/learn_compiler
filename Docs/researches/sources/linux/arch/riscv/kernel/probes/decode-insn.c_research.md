# Research: sources/linux/arch/riscv/kernel/probes/decode-insn.c

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/decode-insn.c`. Return: INSN_REJECTED     If instruction is one not allowed to kprobe, INSN_GOOD_NO_SLOT If instruction is supported but doesn't use its slot. Reject instructions list: Simulate instructions list:

## Important APIs/Data Structures
Top-level routines include `riscv_probe_decode_insn`. Important type declarations include `enum probe_insn __kprobes`.

## Control Flow
Top-level flow is organized around `riscv_probe_decode_insn`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/kernel.h>`, `<linux/kprobes.h>`, `<linux/module.h>`, `<linux/kallsyms.h>`, `<asm/sections.h>`, `"decode-insn.h"`, `"simulate-insn.h"`.

## Integration Points
Within the allowed subset, `riscv_probe_decode_insn` is referenced by `decode-insn.h`, `kprobes.c`, `uprobes.c`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.

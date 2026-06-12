# Research: sources/linux/arch/riscv/kernel/probes/decode-insn.h

## Purpose
This file provides RISC-V probe and instrumentation support in `sources/linux/arch/riscv/kernel/probes/decode-insn.h`. #ifndef _RISCV_KERNEL_KPROBES_DECODE_INSN_H #define _RISCV_KERNEL_KPROBES_DECODE_INSN_H #include <asm/sections.h> #include <asm/kprobes.h> enum probe_insn { INSN_REJECTED, INSN_GOOD_NO_SLOT,

## Important APIs/Data Structures
Important type declarations include `enum probe_insn {`; `enum probe_insn __kprobes`. Key macros include `#define _RISCV_KERNEL_KPROBES_DECODE_INSN_H`.

## Control Flow
Most of the logic is expressed through definitions, declarations, or registration metadata rather than a long sequence of top-level functions.

## Dependencies
Primary headers: `<asm/sections.h>`, `<asm/kprobes.h>`.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.

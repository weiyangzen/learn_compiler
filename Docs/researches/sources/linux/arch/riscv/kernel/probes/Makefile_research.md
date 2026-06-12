# Research: sources/linux/arch/riscv/kernel/probes/Makefile

## Purpose
This Kbuild fragment controls how `sources/linux/arch/riscv/kernel/probes/Makefile` contributes objects, flags, and generated artifacts to the RISC-V kernel build.

## Important APIs/Data Structures
Important build declarations include `obj-$(CONFIG_KPROBES)		+= kprobes.o decode-insn.o simulate-insn.o`; `obj-$(CONFIG_RETHOOK)		+= rethook.o rethook_trampoline.o`; `obj-$(CONFIG_UPROBES)		+= uprobes.o decode-insn.o simulate-insn.o`; `CFLAGS_REMOVE_simulate-insn.o = $(CC_FLAGS_FTRACE)`; `CFLAGS_REMOVE_rethook.o = $(CC_FLAGS_FTRACE)`; `CFLAGS_REMOVE_rethook_trampoline.o = $(CC_FLAGS_FTRACE)`.

## Control Flow
The file is declarative: Kbuild evaluates symbol lists and per-object flags in order, then uses the generated target rules to produce the final arch objects.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies. The surrounding configuration directly decides whether these objects, tests, or generated outputs are materialized.

## Integration Points
Integration is local to the RISC-V arch subtree through direct calls, shared structs, and feature-dependent object selection.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization. Build-rule drift can disable coverage or emit the wrong artifact without any runtime code path making the problem obvious.

## Test/Build Signals
Build-facing lines include `obj-$(CONFIG_KPROBES)		+= kprobes.o decode-insn.o simulate-insn.o`; `obj-$(CONFIG_RETHOOK)		+= rethook.o rethook_trampoline.o`; `obj-$(CONFIG_UPROBES)		+= uprobes.o decode-insn.o simulate-insn.o`; `CFLAGS_REMOVE_simulate-insn.o = $(CC_FLAGS_FTRACE)`; `CFLAGS_REMOVE_rethook.o = $(CC_FLAGS_FTRACE)`.

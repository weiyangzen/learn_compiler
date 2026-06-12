# Research: sources/linux/arch/riscv/kernel/tests/kprobes/Makefile

## Purpose
This Kbuild fragment controls how `sources/linux/arch/riscv/kernel/tests/kprobes/Makefile` contributes objects, flags, and generated artifacts to the RISC-V kernel build.

## Important APIs/Data Structures
Important build declarations include `obj-$(CONFIG_RISCV_KPROBES_KUNIT) += kprobes_riscv_kunit.o`; `kprobes_riscv_kunit-objs := test-kprobes.o test-kprobes-asm.o`.

## Control Flow
The file is declarative: Kbuild evaluates symbol lists and per-object flags in order, then uses the generated target rules to produce the final arch objects.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies. The surrounding configuration directly decides whether these objects, tests, or generated outputs are materialized.

## Integration Points
Integration is mainly through the local arch test harness: Kconfig selects the test, the sibling Makefile links it, and helper sources provide the exercised code paths.

## Risks
Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization. Build-rule drift can disable coverage or emit the wrong artifact without any runtime code path making the problem obvious.

## Test/Build Signals
Build-facing lines include `obj-$(CONFIG_RISCV_KPROBES_KUNIT) += kprobes_riscv_kunit.o`; `kprobes_riscv_kunit-objs := test-kprobes.o test-kprobes-asm.o`. This file participates in explicit self-test coverage, so Kconfig selection and the sibling arch test Makefiles are the clearest build/execution signals.

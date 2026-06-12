# Research: sources/linux/arch/riscv/kernel/tests/module_test/Makefile

## Purpose
This Kbuild fragment controls how `sources/linux/arch/riscv/kernel/tests/module_test/Makefile` contributes objects, flags, and generated artifacts to the RISC-V kernel build.

## Important APIs/Data Structures
Important build declarations include `obj-m += test_module_linking.o`; `test_sub := test_sub6.o test_sub8.o test_sub16.o test_sub32.o test_sub64.o`; `test_set := test_set6.o test_set8.o test_set16.o test_set32.o`; `test_module_linking-objs += $(test_sub)`; `test_module_linking-objs += $(test_set)`; `test_module_linking-objs += test_uleb128.o`; `test_module_linking-objs += test_module_linking_main.o`.

## Control Flow
The file is declarative: Kbuild evaluates symbol lists and per-object flags in order, then uses the generated target rules to produce the final arch objects.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies. The surrounding configuration directly decides whether these objects, tests, or generated outputs are materialized.

## Integration Points
Integration is mainly through the local arch test harness: Kconfig selects the test, the sibling Makefile links it, and helper sources provide the exercised code paths.

## Risks
Build-rule drift can disable coverage or emit the wrong artifact without any runtime code path making the problem obvious.

## Test/Build Signals
Build-facing lines include `obj-m += test_module_linking.o`; `test_sub := test_sub6.o test_sub8.o test_sub16.o test_sub32.o test_sub64.o`; `test_set := test_set6.o test_set8.o test_set16.o test_set32.o`; `test_module_linking-objs += $(test_sub)`; `test_module_linking-objs += $(test_set)`.

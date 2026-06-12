# Research: sources/linux/arch/riscv/kernel/tests/Kconfig.debug

## Purpose
This Kconfig file exposes debug and self-test knobs for the RISC-V kernel subtree covered by `sources/linux/arch/riscv/kernel/tests/Kconfig.debug`.

## Important APIs/Data Structures
Important build declarations include `config AS_HAS_ULEB128`; `menuconfig RUNTIME_KERNEL_TESTING_MENU`; `       bool "arch/riscv/kernel runtime Testing"`; `       default y`; `       help`; `config RISCV_MODULE_LINKING_KUNIT`; `       bool "KUnit test riscv module linking at runtime" if !KUNIT_ALL_TESTS`; `       depends on KUNIT`.

## Control Flow
Control flow is menu-driven rather than runtime-driven: symbol visibility, defaults, and dependencies determine which RISC-V debug or test code can ever be compiled.

## Dependencies
The file relies on assembler directives, shell context, or Kbuild/Kconfig state more than ordinary C include dependencies. The surrounding configuration directly decides whether these objects, tests, or generated outputs are materialized.

## Integration Points
Integration is mainly through the local arch test harness: Kconfig selects the test, the sibling Makefile links it, and helper sources provide the exercised code paths.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization. Build-rule drift can disable coverage or emit the wrong artifact without any runtime code path making the problem obvious.

## Test/Build Signals
Build-facing lines include `config AS_HAS_ULEB128`; `menuconfig RUNTIME_KERNEL_TESTING_MENU`; `       bool "arch/riscv/kernel runtime Testing"`; `       default y`; `       help`.

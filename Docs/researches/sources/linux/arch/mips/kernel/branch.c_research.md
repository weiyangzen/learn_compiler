# Research: sources/linux/arch/mips/kernel/branch.c

## Purpose
Implements MIPS branch-delay and compact-branch emulation helpers used after exceptions, including microMIPS and MIPS16e decoding plus return-EPC computation for many ISA variants and optional FPU/DSP branches.

## Important APIs/Data Structures
Important APIs are `__isa_exception_epc`, `__mm_isBranchInstr`, `__microMIPS_compute_return_epc`, `__MIPS16e_compute_return_epc`, `__compute_return_epc_for_insn`, `__compute_return_epc`, and `__insn_is_compact_branch`.

## Control Flow
The code safely fetches the faulting instruction stream, decodes the active ISA mode, evaluates branch conditions against register/FPU/DSP state, updates link registers when required, and rewrites `regs->cp0_epc` to the architecturally correct continuation PC. Unsupported R2/R6/DSP cases force `SIGILL`, bad fetches force `SIGSEGV`, and misaligned EPCs force `SIGBUS`.

## Dependencies
Depends on instruction-format definitions, CPU feature flags, FPU ownership helpers, userspace accessors, and optional probe support. It also uses signal delivery helpers to report decode failures back to user space.

## Integration Points
Integrated into exception handling, single-step/probe logic, and any path that must resume execution correctly after taking an exception in a delay slot or compressed ISA mode.

## Risks
This file is correctness-critical and architecture-dense. A decode bug misdirects execution after faults, which can corrupt user or kernel state in ways that look like random crashes much later.

## Test/Build Signals
Build signal is broad architecture compilation across ISA combinations. Runtime confidence comes from exception-handling tests, probe coverage, and real workloads that fault in branch delay slots or compressed ISAs.

# Research: sources/llvm-project/bolt/test/runtime/RISCV/lit.local.cfg

## Purpose
This local lit configuration gates RISC-V runtime tests to builders with appropriate RISC-V target support.

## Important APIs and Data Structures
It uses lit's `config` object and inherited feature set.

## Control Flow
Lit evaluates it when entering `runtime/RISCV` and marks the directory unsupported when prerequisites are absent.

## Dependencies
It depends on the parent BOLT lit configuration and registered target features.

## Integration Points
It integrates RISC-V runtime tests into the full BOLT suite without running them on incompatible environments.

## Risks
Incorrect conditions can either lose RISC-V coverage or create unsupported-host failures.

## Test/Build Signals
Signals are lit run/skip decisions for RISC-V runtime tests.

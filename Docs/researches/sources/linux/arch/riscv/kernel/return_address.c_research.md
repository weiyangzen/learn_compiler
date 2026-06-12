# Research: sources/linux/arch/riscv/kernel/return_address.c

## Purpose
This file provides RISC-V kernel support code in `sources/linux/arch/riscv/kernel/return_address.c`. This code come from arch/arm64/kernel/return_address.c

## Important APIs/Data Structures
Top-level routines include `save_return_addr`, `return_address`. Important type declarations include `struct return_address_data {`; `struct return_address_data *data = d;`; `struct return_address_data data;`. Exported symbols include `return_address`.

## Control Flow
Top-level flow is organized around `save_return_addr`, `return_address`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/export.h>`, `<linux/kprobes.h>`, `<linux/stacktrace.h>`.

## Integration Points
Exports symbols for wider kernel use: `return_address`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
No dedicated harness is defined in this file alone; the main signal is whether the object is reachable from the arch build and whether any init or exported entry point compiles cleanly.

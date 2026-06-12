# Research: sources/linux/arch/s390/kernel/alternative.c

## Purpose
This file applies s390 alternative instruction patches at runtime based on facility bits, machine features, or speculation-mitigation state.

## Important APIs/data structures
The central entry point is `__apply_alternatives(struct alt_instr *start, struct alt_instr *end, unsigned int ctx)`. Support types and globals include `struct alt_debug`, `machine_features`, and the debug helper `alternative_dump()`.

## Control flow
`__apply_alternatives()` scans the alternative table from `start` to `end` in order. For each entry whose context matches `ctx`, it decides whether replacement applies by checking either `test_facility()`, `test_machine_feature()`, or `nobp_enabled()`, and separately whether debug logging should be emitted from boot-preserved snapshots. When replacement is active, it computes the source and replacement instruction addresses from the embedded offsets and patches the live kernel text with `s390_kernel_write()`.

## Dependencies
It depends on `asm/alternative.h`, `asm/facility.h`, `asm/machine.h`, `asm/nospec-branch.h`, section metadata, and low-level kernel text write support. Debug formatting uses `linux/hex.h` and `linux/printk.h`.

## Integration points
This code is part of the arch runtime-patching path used during boot and feature enablement. It integrates with facility detection, machine-feature detection, and speculation controls.

## Risks
Ordering matters: later alternative entries may overwrite earlier patches, and the code explicitly preserves that scan order. Any bad offset, length, or context flag in the alternative table can patch the wrong bytes into kernel text. Because it modifies executable code, failures are likely catastrophic.

## Test/build signals
There are no unit tests here. Build signals include successful generation of alternative tables and linkage with the arch patching infrastructure. Runtime signals come from successful boot on machines with varying facility sets and, when enabled, coherent alternative debug dumps.

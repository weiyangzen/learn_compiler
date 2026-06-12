# Research: sources/linux/arch/riscv/errata/andes/errata.c

## Purpose
This file implements Andes-specific errata probing, currently focused on enabling a cache-management workaround for affected AX45MP systems.

## Important APIs/data structures
The key routines are `ax45mp_iocp_sw_workaround()`, `errata_probe_iocp()`, and `andes_errata_patch_func()`. It hardcodes the affected `marchid`, `mimpid`, and Andes SBI extension IDs used to query the workaround requirement.

## Control flow
During `andes_errata_patch_func()`, the boot-stage path calls `errata_probe_iocp()` once. That helper checks whether the relevant Kconfig is enabled, verifies the CPU ID pair, performs an Andes SBI call, and if the platform confirms the workaround is needed, sets `riscv_cbom_block_size = 1` and marks noncoherent cache management support available. No instruction patching is performed yet.

## Dependencies
It depends on the alternative-patching framework’s callback signature, SBI call support, cache-management globals, vendor extension headers, and Andes-related Kconfig symbols.

## Integration points
The architecture errata dispatcher calls `andes_errata_patch_func()` as part of vendor alternative processing. The result feeds into generic cache-block management code by advertising a minimal block size and noncoherent support.

## Risks
The workaround hinges on exact CPU identification plus firmware cooperation through SBI. False positives would enable nonstandard cache handling on unaffected systems; false negatives would leave broken noncoherent behavior unfixed.

## Test/build signals
Signals include clean compilation, correct callback wiring, successful SBI probing on affected hardware, and observed cache-maintenance correctness on AX45MP platforms that need the workaround.

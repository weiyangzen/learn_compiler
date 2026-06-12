# Research: sources/linux/arch/s390/include/asm/machine.h

## Purpose
Defines the runtime machine-feature bitset used by s390 to describe environment and facility properties such as relocated lowcore, SCC, virtualization mode, and diagnostic support.

## Important APIs/data structures
Important elements are the `MFEATURE_*` constants, global `machine_features[1]`, mutators `set_machine_feature()`/`clear_machine_feature()`, and testers `test_machine_feature()` plus the generated `machine_has_*()` helpers like `machine_has_vm()` and `machine_has_lpar()`.

## Control flow
Feature checks either read the runtime bitset or, for compile-time-constant queries outside the decompressor, use `ALTERNATIVE`-based `asm goto` in `__test_machine_feature_constant()` so patched code can turn checks into near-constant branches.

## Dependencies
Depends on bitops and the alternatives framework. The split between decompressor and normal kernel is explicit.

## Integration points
Used across the s390 architecture wherever code must branch on machine mode or optional facilities, including lowcore relocation, virtualization-sensitive paths, and no-spec or I/O features.

## Risks
Feature numbering becomes a cross-file ABI because alternatives patching refers to the same numeric IDs. Wrong feature initialization or misuse of constant checks can make code take a permanently wrong path after alternatives are applied.

## Test/build signals
Signals come from boot-time feature detection and runtime path selection on different environments such as bare metal, LPAR, z/VM, and KVM. The presence of both dynamic and alternative-patched checks makes platform coverage important.

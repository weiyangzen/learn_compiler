# Research: sources/llvm-project/lld/test/ELF/common-shared.s

## Purpose
Checks common-symbol size selection when common definitions are merged with shared-object definitions in different input orders.

## Important APIs/Data Structures
Uses split-file sources `small.s` and `big.s`, each defining global common symbol `com` with sizes 1 and 16, and shared objects built from those objects.

## Control Flow
The test links common-before-shared, shared-before-common, and smaller-shared-before-larger-common combinations. `llvm-readelf -s` confirms the final symbol size is the maximum size.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Covers symbol table merging for common versus shared definitions and overwrite paths in lld's symbol resolution.

## Risks
Input-order-sensitive symbol merging can under-allocate copy/common storage or publish an incorrect dynamic symbol size.

## Test/Build Signals
All variants must show `com` as a global object with size 16.

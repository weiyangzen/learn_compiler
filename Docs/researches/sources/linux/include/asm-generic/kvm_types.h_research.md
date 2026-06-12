# Research: sources/linux/include/asm-generic/kvm_types.h

## Purpose
Provides generic KVM type include guard scaffolding for architecture-neutral consumers. The file is intentionally small, acting as a stable include point rather than a feature implementation.

## Important APIs/Data Structures
- This header is mostly declarative glue: it exposes include guards, include dependencies, or linker/ABI constants rather than standalone C functions.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through architecture include wrappers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Virtualization hooks must keep stub behavior cheap for non-virtualized builds while matching hypervisor calling conventions when enabled.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Virtualized boot tests with and without the relevant hypervisor configuration verify both real hooks and stubs.

# Research: sources/linux/tools/testing/selftests/powerpc/vphn/asm/vphn.h

## Purpose
Public constants and prototype for Virtual Processor Home Node associativity queries. This file has 24 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `hcall_vphn`. Key macros/constants: `_ASM_POWERPC_VPHN_H`, `VPHN_REGISTER_COUNT`, `VPHN_ASSOC_BUFSIZE`, `VPHN_FLAG_VCPU`, `VPHN_FLAG_PCPU`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: VPHN constants and 64-bit PowerPC build assumptions.

## Integration Points
Integrates with VPHN topology tests by providing build settings or the public constants used by associativity-query code.

## Risks
main risk is architecture drift: constants, syscall numbers, or helper prototypes must remain aligned with kernel headers and the local harness.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.

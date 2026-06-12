# Research: sources/linux/arch/x86/include/asm/cpufeatures.h

## Purpose
Enumerates the x86 feature-bit namespace and bug-bit namespace that back `cpuinfo_x86.x86_capability` and related masks.

## Important APIs/Data Structures
Important types or enums: `extensions`. Notable macros/constants: `_ASM_X86_CPUFEATURES_H`, `NCAPINTS`, `NBUGINTS`, `X86_FEATURE_FPU`, `X86_FEATURE_VME`, `X86_FEATURE_DE`, `X86_FEATURE_PSE`, `X86_FEATURE_TSC`, `X86_FEATURE_MSR`, `X86_FEATURE_PAE`, `X86_FEATURE_MCE`, `X86_FEATURE_CX8`.

## Control Flow
This is a definition-only header. Other code uses the symbolic indices to set, clear, test, and advertise features.

## Dependencies
The header has no direct `#include` dependencies, which usually means it expects surrounding include order to supply types or it only forwards declarations/macros.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to CPU capability bit management.

## Risks
Feature numbering is ABI-like within the kernel. Reordering or mislabeling bits breaks feature detection across many subsystems.

## Test/Build Signals
Relevant signals are 470 macro/constant definition(s), header size of about 577 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

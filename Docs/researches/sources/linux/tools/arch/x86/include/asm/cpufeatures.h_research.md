# Research: sources/linux/tools/arch/x86/include/asm/cpufeatures.h

## Purpose
`cpufeatures.h` is the tools copy of the x86 CPU feature bit namespace. It assigns stable numeric bit positions for architectural CPUID features, Linux-synthesized features, virtualization flags, security mitigation capabilities, microarchitecture markers, and known CPU bug flags.

## Important APIs/Data Structures
- `NCAPINTS` and `NBUGINTS` size the feature and bug bit arrays.
- `X86_FEATURE_*` macros encode feature IDs as `word * 32 + bit`.
- `X86_BUG_*` macros encode bug IDs in the bug bitmap.
- The file groups definitions by CPUID leaf/register or Linux-defined semantic word, which is part of the contract with feature decoding code.

## Control Flow
There is no runtime control flow. The preprocessor exposes integer constants that downstream C code uses for bit tests, generated tables, feature strings, and alternative instruction patching.

## Dependencies
- Consumers depend on Linux bitset conventions for CPU capabilities.
- Comments reference `/proc/cpuinfo` naming policy and `kernel/cpu/cpuid-deps.c` feature dependency maintenance.
- Tool-side consumers include code that needs feature IDs without including the full kernel arch tree.

## Integration Points
- Used by x86 alternative patching headers and assembly, including optimized `memcpy_64.S` and `memset_64.S`.
- Kept in sync with the kernel arch header so tools can interpret feature words consistently.
- Provides shared names for perf, objtool, cpuid-related tooling, and low-level helper code.

## Risks
- Numeric drift from the kernel copy can make tools test or advertise the wrong feature.
- Adding dependent features without updating dependency tables can create inconsistent CPU capability exposure.
- Comments with quoted names are user-visible in `/proc/cpuinfo` in the kernel copy, so accidental renames can affect ABI-like behavior.

## Test/Build Signals
- Compile-time signal is successful inclusion by tools using `X86_FEATURE_*`.
- Runtime signal comes indirectly from tools or assembly alternatives selecting paths for features such as FSRM and FSRS.
- Diffing against the authoritative kernel header is the main regression check because this file is a constant contract.

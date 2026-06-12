# Research: sources/linux/arch/x86/include/asm/cpufeature.h

## Purpose
Defines the active x86 CPU-feature query and mutation API, bridging raw capability bitmaps to build-time alternatives and runtime feature tests.

## Important APIs/Data Structures
Key callable interfaces: `setup_clear_cpu_cap`, `clear_cpu_cap`, `check_cpufeature_deps`. Important types or enums: `cpuid_leafs`, `cpuinfo_x86`. Notable macros/constants: `_ASM_X86_CPUFEATURE_H`, `x86_bug_flag`, `test_cpu_cap`, `cpu_has`, `this_cpu_has`, `cpu_feature_enabled`, `boot_cpu_has`, `set_cpu_cap`, `setup_force_cpu_cap`, `setup_force_cpu_bug`, `static_cpu_has`, `cpu_has_bug`.

## Control Flow
Callers use macros such as `cpu_has`, `boot_cpu_has`, and `static_cpu_has`; these either fold constants, test capability arrays, or branch through alternative-patched paths.

## Dependencies
Direct dependencies are `asm/processor.h`, `asm/asm.h`, `linux/bitops.h`, `asm/alternative.h`, `asm/cpufeaturemasks.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs CPU capability bit management includes this header and then calls or expands the exported names directly.

## Risks
Incorrect feature plumbing can miscompile alternative instruction patching or expose kernel code paths on unsupported CPUs.

## Test/Build Signals
Relevant signals are compile-time coupling to 5 include(s), 3 declared or inline API surface(s), 21 macro/constant definition(s), header size of about 143 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

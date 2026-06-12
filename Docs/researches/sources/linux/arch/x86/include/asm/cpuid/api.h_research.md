# Research: sources/linux/arch/x86/include/asm/cpuid/api.h

## Purpose
Provides typed raw CPUID accessors, per-register helpers, hypervisor-signature probing, and sanitized parsing helpers for special leaves such as `0x2`.

## Important APIs/Data Structures
Key callable interfaces: `cpuid_feature`. Important types or enums: `cpuid_regs_idx`, `leaf_0x2_regs`, `leaf_0x2_table`. Notable macros/constants: `_ASM_X86_CPUID_API_H`, `NATIVE_CPUID_REG`, `cpuid_subleaf`, `cpuid_leaf`, `cpuid_subleaf_reg`, `cpuid_leaf_reg`, `for_each_possible_cpuid_base_hypervisor`, `for_each_cpuid_0x2_desc`.

## Control Flow
The flow begins with raw `native_cpuid`/`__cpuid`, layers generic helpers like `cpuid()` and `cpuid_count()`, and then builds typed convenience macros and parsers on top.

## Dependencies
Direct dependencies are `asm/cpuid/types.h`, `linux/build_bug.h`, `linux/types.h`, `asm/string.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs raw CPU identification and leaf parsing includes this header and then calls or expands the exported names directly.

## Risks
CPUID is the root of many feature decisions. Incorrect register clearing, paravirt interception, or descriptor sanitization would skew later capability logic.

## Test/Build Signals
Relevant signals are compile-time coupling to 4 include(s), 1 declared or inline API surface(s), 8 macro/constant definition(s), header size of about 293 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

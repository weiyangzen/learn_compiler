# Research: sources/linux/arch/x86/include/asm/cmpxchg.h

## Purpose
Defines the core x86 exchange and compare-exchange primitives used by atomic operations and lock-free algorithms across the architecture.

## Important APIs/Data Structures
Key callable interfaces: `__xchg_wrong_size`, `__cmpxchg_wrong_size`, `__xadd_wrong_size`, `__add_wrong_size`. Notable macros/constants: `ASM_X86_CMPXCHG_H`, `__X86_CASE_B`, `__X86_CASE_W`, `__X86_CASE_L`, `__X86_CASE_Q`, `__X86_CASE_Q`, `__xchg_op`, `arch_xchg`, `__raw_cmpxchg`, `__cmpxchg`, `__sync_cmpxchg`, `__cmpxchg_local`.

## Control Flow
Macro dispatch selects byte, word, long, or quad instruction forms at compile time and can emit locked, synchronized, or local-only sequences as needed.

## Dependencies
Direct dependencies are `linux/compiler.h`, `asm/cpufeatures.h`, `asm/alternative.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs compare-exchange and exchange primitives includes this header and then calls or expands the exported names directly.

## Risks
All higher-level atomic code trusts these width-specific paths. Wrong constraints, wrong size dispatch, or missing memory clobbers would create pervasive corruption.

## Test/Build Signals
Relevant signals are compile-time coupling to 3 include(s), 4 declared or inline API surface(s), 24 macro/constant definition(s), header size of about 245 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

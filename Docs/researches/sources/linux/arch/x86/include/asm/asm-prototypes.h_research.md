# Research: sources/linux/arch/x86/include/asm/asm-prototypes.h

## Purpose
Provides x86-specific interfaces for x86 architecture support. In this header, the interface is expressed through 1 callable helper(s) plus preprocessor constants that let higher layers inline arch-specific behavior.

## Important APIs/Data Structures
Key callable interfaces: `cmpxchg8b_emu`.

## Control Flow
Runtime flow is shallow in this header because it mostly exposes declarations. Callers invoke the exported entry points elsewhere in the architecture code, and this file defines the contract and expected sequencing.

## Dependencies
Direct dependencies are `asm/ftrace.h`, `linux/uaccess.h`, `linux/pgtable.h`, `asm/string.h`, `asm/page.h`, `asm/checksum.h`, `asm/mce.h`, `asm-generic/asm-prototypes.h`, `asm/special_insns.h`, `asm/preempt.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on. The dependency fan-in is larger than the sample shown here (14 includes total).

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs x86 architecture support includes this header and then calls or expands the exported names directly.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 14 include(s), 1 declared or inline API surface(s), header size of about 26 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

# Research: sources/linux/arch/x86/include/asm/cpuidle_haltpoll.h

## Purpose
Provides x86-specific interfaces for raw CPU identification and leaf parsing. In this header, the interface is expressed through 2 callable helper(s) plus preprocessor constants that let higher layers inline arch-specific behavior.

## Important APIs/Data Structures
Key callable interfaces: `arch_haltpoll_enable`, `arch_haltpoll_disable`. Notable macros/constants: `_ARCH_HALTPOLL_H`.

## Control Flow
Runtime flow is shallow in this header because it mostly exposes declarations. Callers invoke the exported entry points elsewhere in the architecture code, and this file defines the contract and expected sequencing.

## Dependencies
The header has no direct `#include` dependencies, which usually means it expects surrounding include order to supply types or it only forwards declarations/macros.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs raw CPU identification and leaf parsing includes this header and then calls or expands the exported names directly.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are 2 declared or inline API surface(s), 1 macro/constant definition(s), header size of about 9 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

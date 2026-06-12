# Research: sources/linux/arch/x86/include/asm/crash.h

## Purpose
Provides x86-specific interfaces for x86 architecture support. In this header, the interface is expressed through 3 callable helper(s) plus preprocessor constants that let higher layers inline arch-specific behavior.

## Important APIs/Data Structures
Key callable interfaces: `crash_load_segments`, `crash_setup_memmap_entries`, `crash_smp_send_stop`. Important types or enums: `kimage`, `boot_params`. Notable macros/constants: `_ASM_X86_CRASH_H`.

## Control Flow
Runtime flow is shallow in this header because it mostly exposes declarations. Callers invoke the exported entry points elsewhere in the architecture code, and this file defines the contract and expected sequencing.

## Dependencies
The header has no direct `#include` dependencies, which usually means it expects surrounding include order to supply types or it only forwards declarations/macros.

## Integration Points
Integration happens through inlining or external implementation of the declared helpers. Any x86 code that needs x86 architecture support includes this header and then calls or expands the exported names directly.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are 3 declared or inline API surface(s), 1 macro/constant definition(s), header size of about 13 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.

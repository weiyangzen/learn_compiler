# Research: sources/linux/arch/um/include/asm/bpf_perf_event.h

## Purpose
- Supplies UML-specific architecture glue for `bpf_perf_event.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- This file is mostly declarative; its main API surface is the fact that other UML code includes or evaluates it.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `asm-generic/bpf_perf_event.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm-generic/bpf_perf_event.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

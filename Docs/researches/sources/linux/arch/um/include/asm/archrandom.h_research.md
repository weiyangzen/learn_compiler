# Research: sources/linux/arch/um/include/asm/archrandom.h

## Purpose
- Provides UML architecture random hooks by forwarding entropy requests to the host `getrandom` wrapper and explicitly leaving seed-long support unimplemented.

## Important APIs/Data Structures
- Primary callable surface includes `arch_get_random_longs`, `arch_get_random_seed_longs`, `os_getrandom`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `arch_get_random_longs`, `arch_get_random_seed_longs`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `linux/types.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/types.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

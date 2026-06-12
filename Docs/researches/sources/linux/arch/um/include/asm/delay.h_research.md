# Research: sources/linux/arch/um/include/asm/delay.h

## Purpose
- Supplies UML-specific architecture glue for `delay.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `um_ndelay`, `um_udelay`.
- Important constants/macros include `ndelay`, `udelay`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `um_ndelay`, `um_udelay`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm-generic/delay.h`, `linux/time-internal.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm-generic/delay.h`, `linux/time-internal.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

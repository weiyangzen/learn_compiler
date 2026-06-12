# Research: sources/linux/arch/um/include/asm/smp.h

## Purpose
- Supplies UML-specific architecture glue for `smp.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `arch_smp_send_reschedule`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`.
- Important constants/macros include `raw_smp_processor_id`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `linux/cpumask.h`, `shared/smp.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/cpumask.h`, `shared/smp.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

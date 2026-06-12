# Research: sources/linux/arch/um/kernel/gprof_syms.c

## Purpose
- Exports `mcount` so UML builds with gprof support can link profiling callbacks correctly.

## Important APIs/Data Structures
- Primary callable surface includes `mcount`.
- Exported symbols are `mcount`.

## Control Flow
- This file contains little direct runtime logic; its effect is mostly declarative.

## Dependencies
- It directly includes `linux/module.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- The file publishes integration hooks to the wider UML tree through exported symbols `mcount`.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- Link-time visibility is signaled by exports `mcount`.
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.

# Research: sources/linux/arch/um/include/asm/vmlinux.lds.h

## Purpose
- Defines linker-script layout details for UML, controlling how sections, setup tables, and architecture-specific symbols are placed into the final image.

## Important APIs/Data Structures
- This file is mostly declarative; its main API surface is the fact that other UML code includes or evaluates it.

## Control Flow
- The linker consumes this file top-to-bottom, assigning symbols and laying out sections in the exact order described by the script.
- Initialization arrays, setup tables, discard rules, and special UML sections are placed by declaration order rather than runtime code.

## Dependencies
- It directly includes `asm/thread_info.h`, `asm-generic/vmlinux.lds.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.
- Its dependencies are symbol names and section macros exported by other linker fragments and generated headers, so name drift is more important than function-call coupling.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- The main hazard is silent drift: a renamed object, section, or wrapper assumption can break the architecture build or produce subtle link-time layout regressions.

## Test/Build Signals
- The strongest signal is a clean final link plus any section-size assertions passing; failures usually surface immediately at link time.

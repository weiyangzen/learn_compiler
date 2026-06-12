# Research: sources/linux/arch/um/kernel/dyn.lds.S

## Purpose
- Defines the full UML dynamic linker script, stitching UML-specific sections together with generic kernel, constructor, TLS, relocation, and debug ranges.

## Important APIs/Data Structures
- This file is mostly declarative; its main API surface is the fact that other UML code includes or evaluates it.

## Control Flow
- The linker consumes this file top-to-bottom, assigning symbols and laying out sections in the exact order described by the script.
- Initialization arrays, setup tables, discard rules, and special UML sections are placed by declaration order rather than runtime code.

## Dependencies
- It directly includes `asm/vmlinux.lds.h`, `asm/page.h`, `asm/common.lds.S`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.
- Its dependencies are symbol names and section macros exported by other linker fragments and generated headers, so name drift is more important than function-call coupling.

## Integration Points
- It plugs into the wider UML architecture by being called from boot, scheduler, memory, or subsystem code rather than by exporting a standalone public API.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.
- The main hazard is silent drift: a renamed object, section, or wrapper assumption can break the architecture build or produce subtle link-time layout regressions.

## Test/Build Signals
- The strongest signal is a clean final link plus any section-size assertions passing; failures usually surface immediately at link time.

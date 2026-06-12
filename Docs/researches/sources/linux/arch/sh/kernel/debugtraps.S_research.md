# Research: sources/linux/arch/sh/kernel/debugtraps.S

## Purpose
Defines the debug trap vector table for SH exception dispatch. The table maps low-level debug-related exception slots to the corresponding trap handlers.

## Important APIs/Data Structures
- Key entry labels: `debug_trap_table`

## Control Flow
The file is mostly declarative assembly. ENTRY(debug_trap_table) emits a fixed sequence of handler addresses, including the breakpoint trap handler for the relevant vector slot, for use by the architecture’s exception machinery.

## Dependencies
- Included headers indicate dependencies on `linux/sys.h`, `linux/linkage.h`.

## Integration Points
Consumed by trap setup code that installs or references the debug trap table. It pairs with higher-level handlers implemented in kgdb, hw_breakpoint, and generic trap code rather than containing policy itself.

## Risks
Vector table ordering must exactly match the CPU’s debug exception encoding. A shifted entry routes breakpoints or single-step traps to the wrong handler very early, making debugging facilities unusable or destabilizing exception entry.

## Test/Build Signals
- Build signal is correct assembly of debug_trap_table and referenced handlers. Runtime signals are successful delivery of breakpoint/debug exceptions to the intended C handlers without vector misdispatch.
- Assembly-specific signal: the named ENTRY labels must assemble and link at the expected addresses.

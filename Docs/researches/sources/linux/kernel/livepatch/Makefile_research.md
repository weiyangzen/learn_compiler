# Research: sources/linux/kernel/livepatch/Makefile

## Purpose
`livepatch/Makefile` defines the object composition for the kernel livepatch subsystem. It builds the livepatch core only when `CONFIG_LIVEPATCH` is enabled.

## Important APIs and Data Structures
- Build rule: `obj-$(CONFIG_LIVEPATCH) += livepatch.o`.
- Composite object list: `livepatch-objs := core.o patch.o shadow.o state.o transition.o`.

## Control Flow
There is no runtime control flow in this Makefile. Kbuild includes `livepatch.o` when `CONFIG_LIVEPATCH=y`, and that composite object is linked from the listed implementation objects.

## Dependencies
The Makefile depends on Kbuild composite-object semantics and the `CONFIG_LIVEPATCH` option defined in `livepatch/Kconfig`.

## Integration Points
- Connects Kconfig selection to actual compilation of the livepatch subsystem.
- The object list maps the subsystem into core registration, patch handling, shadow variables, state management, and transition handling implementation files.

## Risks
- Any missing object in `livepatch-objs` would produce unresolved symbols or incomplete livepatch behavior.
- If `CONFIG_LIVEPATCH` dependency logic changes, this Makefile remains the final build gate.

## Test/Build Signals
- With `CONFIG_LIVEPATCH=y`, build output should compile and link `core.o`, `patch.o`, `shadow.o`, `state.o`, and `transition.o` into `livepatch.o`.
- With `CONFIG_LIVEPATCH=n`, no livepatch objects from this directory should be linked.

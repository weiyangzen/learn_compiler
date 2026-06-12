# Research: sources/linux/drivers/dibs/Makefile

## Purpose
Defines how the DIBS driver objects are assembled. It always includes the class core object and conditionally links the loopback implementation when loopback support is enabled.

## Important APIs/data structures
- `dibs-y += dibs_main.o`: unconditional core object list.
- `obj-$(CONFIG_DIBS) += dibs.o`: builds the aggregate module/object when DIBS is selected.
- `dibs-$(CONFIG_DIBS_LO) += dibs_loopback.o`: optional loopback backend inclusion.

## Control flow
There is no runtime control flow. Kbuild expands the per-config object lists so that `dibs.o` is composed from `dibs_main.o` and optionally `dibs_loopback.o`.

## Dependencies
- `CONFIG_DIBS` and `CONFIG_DIBS_LO` from the adjacent Kconfig.
- Kbuild's composite-object linking rules.

## Integration points
- Ties the class-layer implementation in `dibs_main.c` to the loopback transport in `dibs_loopback.c`.
- Produces the single logical DIBS module/object expected by the rest of the kernel.

## Risks
- Because the loopback object is linked into the same aggregate object, bugs in the optional backend still affect the core module build when enabled.
- There is no per-file isolation at module granularity; debugging or size analysis must consider the aggregate `dibs.o`.

## Test/build signals
- Build signal: selecting `CONFIG_DIBS=m` should yield a module with at least `dibs_main.o`.
- Build signal: selecting `CONFIG_DIBS_LO=y` should change the linked contents of `dibs.o`.
- Negative signal: with `CONFIG_DIBS` unset, none of these objects should be emitted.

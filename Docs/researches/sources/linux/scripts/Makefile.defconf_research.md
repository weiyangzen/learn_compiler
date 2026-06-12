# Research: sources/linux/scripts/Makefile.defconf

## Purpose
`Makefile.defconf` provides helper macros for merged defconfig targets.

## Important APIs/data structures
It defines `cmd_merge_fragments`, `merge_into_defconfig`, and `merge_into_defconfig_override`. The helpers invoke `scripts/kconfig/merge_config.sh` and then `make olddefconfig`.

## Control flow
A caller passes a base config and fragment names. The macro merges them into the object tree and runs `olddefconfig`; the override variant passes `-Q` to suppress override warnings.

## Dependencies
It depends on architecture config fragments, `merge_config.sh`, the top-level Makefile, and Kconfig.

## Integration points
Architecture makefiles use these macros to define convenience defconfig targets composed from a base plus feature fragments.

## Risks
Fragment ordering and override behavior can change final `.config` semantics. Missing fragments fail during merge.

## Test/build signals
Successful invocation leaves an updated `.config` after `olddefconfig` with merged settings applied.

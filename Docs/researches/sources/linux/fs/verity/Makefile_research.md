# Research: sources/linux/fs/verity/Makefile

## Purpose
This Makefile lists the fs-verity objects built when `CONFIG_FS_VERITY` is enabled and conditionally adds signature support when `CONFIG_FS_VERITY_BUILTIN_SIGNATURES` is enabled.

## Important APIs/data structures
The build variables are `obj-$(CONFIG_FS_VERITY)` and `obj-$(CONFIG_FS_VERITY_BUILTIN_SIGNATURES)`. Core objects include `enable.o`, `hash_algs.o`, `init.o`, `measure.o`, `open.o`, `pagecache.o`, `read_metadata.o`, and `verify.o`. Signature support adds `signature.o`.

## Control flow
Kbuild compiles the listed objects into the kernel when the corresponding boolean config symbols are true. Since fs-verity is a bool rather than tristate here, these objects are built-in rather than a separate module.

## Dependencies
The object list depends on symbols from the local Kconfig. Header dependencies, including `fsverity_private.h`, are discovered by normal compiler dependency generation. Signature symbols are only linked when the signature config is enabled; otherwise inline stubs in the private header satisfy callers.

## Integration points
The Makefile composes the subsystem initialized by `late_initcall(fsverity_init)` in `init.c`. Supporting filesystems link against exported fs-verity helpers from these objects.

## Risks
Omitting an object would break exported helper availability or initialization. Adding signature code unconditionally would break builds without signature dependencies, while excluding it when configured would leave keyring and verification functions unresolved.

## Test/build signals
Compile `CONFIG_FS_VERITY=y` with `CONFIG_FS_VERITY_BUILTIN_SIGNATURES=n` and `y`. Symbol coverage should include exported enable, measure, read-metadata, open, pagecache, and verify helpers. Signature builds should include the `.fs-verity` keyring initialization path.

# Research: sources/linux/scripts/Makefile.modinst

## Purpose
`Makefile.modinst` installs kernel modules and module metadata into `$(MODLIB)`.

## Important APIs/data structures
It computes `install-y`, `modules` from `modules.order`, destination `dst`, compression suffixes, strip/sign commands, `depmod` target, and metadata installs for `modules.order`, `modules.builtin`, `modules.builtin.modinfo`, and optional ranges.

## Control flow
For in-tree installs it removes old module/build directories, creates the build symlink, installs module order and built-in metadata, maps module objects to destination `.ko` paths, creates directories, copies modules, strips if requested, signs if configured, compresses if configured, and runs depmod. In sign-only mode it signs existing destination modules.

## Dependencies
It depends on built `.ko` files, `modules.order`, `MODLIB`, `cp`, `strip`, `sign-file`, compression tools, and `depmod.sh`.

## Integration points
Used by `modules_install` and sign-only workflows for in-tree and external modules.

## Risks
Installation paths cannot contain `%` or `:`. External module signing failures are ignored deliberately. Compression changes destination suffixes and must align with depmod expectations.

## Test/build signals
`make modules_install` should populate `MODLIB`, update module metadata, optionally sign/compress modules, and run depmod.

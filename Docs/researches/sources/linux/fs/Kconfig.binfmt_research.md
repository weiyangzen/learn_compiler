# Research: sources/linux/fs/Kconfig.binfmt

## Purpose
Defines executable binary format configuration options.

## Important APIs/data structures
Important symbols are `BINFMT_ELF`, `BINFMT_ELF_KUNIT_TEST`, `COMPAT_BINFMT_ELF`, `BINFMT_ELF_FDPIC`, `ELFCORE`, `CORE_DUMP_DEFAULT_ELF_HEADERS`, `BINFMT_SCRIPT`, `BINFMT_FLAT`, `BINFMT_ZFLAT`, `BINFMT_MISC`, `COREDUMP`, and `EXEC_KUNIT_TEST`.

## Control flow
Kconfig exposes the `Executable file formats` menu, sets defaults for common ELF/script support, gates FDPIC/FLAT formats by architecture capability, and enables KUnit tests when requested.

## Dependencies
Depends on architecture symbols, `MMU`, `COMPAT`, `KUNIT`, ELF core support, zlib inflate for compressed FLAT, and expert/default policy symbols.

## Integration points
Integrated by top-level fs Kconfig so `fs/Makefile` can compile binfmt loaders and core-dump support according to selected symbols.

## Risks
Changing defaults can affect system bootability because ELF and script loaders are foundational. Architecture dependency errors can expose loaders on unsupported targets. Core dump defaults affect debugger compatibility and disk output.

## Test/build signals
Signals are Kconfig parse/menu behavior and Makefile inclusion of `binfmt_elf.o`, `binfmt_script.o`, `binfmt_misc.o`, `binfmt_flat.o`, and related test objects.

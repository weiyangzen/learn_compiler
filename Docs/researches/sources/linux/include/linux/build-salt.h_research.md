# Research: sources/linux/include/linux/build-salt.h

## Purpose
Defines the ELF note used to embed the configured Linux build salt into kernel objects.

## Important APIs/Data Structures
`LINUX_ELFNOTE_BUILD_SALT` defines the note type. `BUILD_SALT` expands differently for assembler and C contexts, using `ELFNOTE()` or `ELFNOTE32()` with `CONFIG_BUILD_SALT`.

## Control Flow
There is no runtime control flow. The macro emits note data at build/assembly time.

## Dependencies
Includes `linux/elfnote.h` and depends on the `CONFIG_BUILD_SALT` configuration symbol.

## Integration Points
Used by build/link code paths that need a reproducible or identifying ELF note in kernel artifacts.

## Risks
If `CONFIG_BUILD_SALT` is absent or malformed, build output can fail or lose the intended note. C and assembler forms must remain aligned with ELF note expectations.

## Test/Build Signals
Successful compile/assembly and inspection of ELF notes validate this file. There is no runtime test surface.

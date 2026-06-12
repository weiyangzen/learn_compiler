# Research: sources/linux/scripts/module-common.c

## Purpose
`module-common.c` emits common module metadata shared by module builds.

## Important APIs/Data Structures
It includes `linux/module.h`, build salt, LTO note, vermagic, optional ORC header, and optional retpoline module info. `BUILD_SALT`, `BUILD_LTO_INFO`, `MODULE_INFO(vermagic, ...)`, and `ORC_HEADER` create ELF metadata.

## Control Flow
There is no runtime control flow; compilation expands macros into module information sections.

## Dependencies
It depends on kernel headers and configuration macros such as `CONFIG_UNWINDER_ORC` and `CONFIG_MITIGATION_RETPOLINE`.

## Integration Points
The file is linked into modules so modinfo/load-time checks can validate vermagic, build salt, LTO status, ORC unwinder metadata, and retpoline compatibility.

## Risks
Header include order matters because `build-salt.h` is included after `module.h` to inherit definitions. Configuration mismatches can change emitted metadata and module load compatibility.

## Test/Build Signals
Signals include module objects containing `.modinfo` entries for vermagic and optional retpoline plus relevant note/header sections.

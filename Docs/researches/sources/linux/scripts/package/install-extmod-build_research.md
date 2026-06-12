# Research: sources/linux/scripts/package/install-extmod-build

## Purpose
`install-extmod-build` installs enough kernel build infrastructure for external module compilation.

## Important APIs/Data Structures
It accepts destination directory. It reads `CONFIG_OBJTOOL`, `CONFIG_DEBUG_INFO_BTF_MODULES`, and `CONFIG_GCC_PLUGINS` from `include/config/auto.conf`. The helper `find_in_scripts()` excludes large/unneeded script subtrees and host tools.

## Control Flow
The script copies source-side Makefiles, architecture include trees, common includes, and scripts, then copies build-output artifacts such as generated headers, `Module.symvers`, config files, objtool, resolve_btfids, and plugin `.so` files. If `CC` differs from `HOSTCC`, it rebuilds host programs under the installed tree, then removes `.cmd` and `.o` files.

## Dependencies
It depends on tar pipelines, Kbuild, generated kernel build outputs, and optional objtool/resolve_btfids artifacts.

## Integration Points
Debian and RPM packaging use it to create `linux-headers` or `kernel-devel` payloads.

## Risks
The copy allowlist must track Kbuild needs for external modules. Rebuilding host tools with a different compiler intentionally excludes C++ tools and GCC plugins.

## Test/Build Signals
A valid destination can be symlinked from `/lib/modules/<release>/build` and used to build an external module.

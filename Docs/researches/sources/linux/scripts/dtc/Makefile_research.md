# Research: sources/linux/scripts/dtc/Makefile

## Purpose
This Makefile builds the kernel-host device tree compiler tools `dtc` and `fdtoverlay`, and wires generated lexer/parser sources into the host build.

## Important APIs/Data Structures
Kbuild variables include `hostprogs-always-$(CONFIG_DTC)`, `hostprogs-always-$(CHECK_DTBS)`, `dtc-objs`, `libfdt-objs`, `libfdt`, `fdtoverlay-objs`, `HOST_EXTRACFLAGS`, and generated-object-specific `HOSTCFLAGS_*`.

## Control Flow
Kbuild evaluates config-dependent host programs, composes object lists for `dtc` and `fdtoverlay`, directly links libfdt objects into `fdtoverlay`, adds include and `NO_YAML` flags, and declares the lexer object dependency on the generated parser header.

## Dependencies
It depends on kernel Kbuild host tool rules, generated flex/bison outputs, the local `libfdt` sources, and the userspace `libfdt_env.h` include path.

## Integration Points
`CONFIG_DTC` and `CHECK_DTBS` decide whether `dtc` is built. `scripts/dtc/dtx_diff`, device-tree build rules, and DT binding checks rely on the resulting host binaries.

## Risks
The comment notes `.gitignore` must stay in sync with host program changes. Generated parser/lexer include paths are fragile if file names or generator outputs change. `NO_YAML` disables YAML output in this kernel build configuration.

## Test/Build Signals
Signals are successful `make scripts` or DTB builds producing `scripts/dtc/dtc` and `scripts/dtc/fdtoverlay`. Rebuild tests should touch parser headers and confirm the lexer object rebuilds.

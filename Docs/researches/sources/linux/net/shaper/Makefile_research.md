# Research: sources/linux/net/shaper/Makefile

## Purpose
This Makefile builds the generic network shaper infrastructure objects into the networking core. It is intentionally small and always includes both the handwritten implementation and generated generic-netlink glue when the directory is part of the kernel build.

## Important APIs/Data Structures
The only build directive is `obj-y += shaper.o shaper_nl_gen.o`. The files correspond to the runtime implementation in `shaper.c` and generated family/policy definitions in `shaper_nl_gen.c`.

## Control Flow
Kbuild descends into this directory from higher-level networking Makefiles and compiles the listed objects into built-in networking code. There are no conditionals, module targets, or per-config object fragments in this file.

## Dependencies
The Makefile assumes surrounding Kbuild logic decides whether `net/shaper` participates in the build. The object files depend on networking core headers, generic netlink, and UAPI net shaper definitions.

## Integration Points
The output contributes `shaper.o` and `shaper_nl_gen.o`, including the `subsys_initcall` that registers the `net_shaper` generic-netlink family. Drivers integrate by exposing `netdev_ops->net_shaper_ops`, not through this Makefile.

## Risks
Because objects are unconditional once the directory is included, missing generated sources or UAPI headers break the build. There is no local config switch here to omit the generated netlink family.

## Test/Build Signals
A successful build should compile both objects and link the generic-netlink family. Regenerating `shaper_nl_gen.c` from the YAML spec should not require Makefile changes.

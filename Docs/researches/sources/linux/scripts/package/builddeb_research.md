# Research: sources/linux/scripts/package/builddeb

## Purpose
`builddeb` installs built kernel artifacts into Debian package staging directories for image, debug, headers, and libc headers packages.

## Important APIs/Data Structures
The positional API is a package name. Functions handle `linux-image-*`, `user-mode-linux-*`, `*-dbg`, `linux-headers-*`, and `linux-libc-dev`. Environment inputs include `KERNELRELEASE`, `ARCH`, `SRCARCH`, `srctree`, `KCONFIG_CONFIG`, `MAKE`, `CROSS_COMPILE`, `DEB_HOST_*`, `READELF`, and `OBJCOPY`.

## Control Flow
The case statement dispatches package type. Image packages install DTBs, modules, System.map, config, image path, and maintainer scripts. Debug packages extract module debuginfo and build-id links. Headers call `install-extmod-build`; libc headers run `headers_install`.

## Dependencies
It depends on Kbuild targets, Debian packaging layout, `run-parts`, `readelf`, `objcopy`, and optional initramfs hook directories.

## Integration Points
`debian/rules` invokes this through `make run-command` during binary package creation.

## Risks
Architecture-specific image path heuristics can be wrong. Debug extraction assumes modules listed in `modules.order` and build IDs are present.

## Test/Build Signals
Signals are populated `debian/<package>/` trees with boot files, modules, maintainer scripts, headers, or debug files ready for debhelper.

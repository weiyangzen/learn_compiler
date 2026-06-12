# Research: sources/linux/scripts/package/kernel.spec

## Purpose
`kernel.spec` is the RPM spec template for building kernel, headers, devel, and optional debuginfo RPMs.

## Important APIs/Data Structures
It expects macros supplied by `mkspec`: `ARCH`, `KERNELRELEASE`, `pkg_release`, `with_devel`, `with_debuginfo_manual`, and `with_debuginfo_rpm`. It defines source files, build requirements, package sections, install scripts, and file lists.

## Control Flow
RPM `%prep` unpacks source, installs config, and applies diff. `%build` runs Kbuild. `%install` installs kernel image, modules, headers, DTBs, development tree, ghost boot files, and debug files. `%post` integrates with `kernel-install`, copies boot artifacts, and runs depmod if needed. `%preun` removes kernel-install entries.

## Dependencies
It depends on rpmbuild, Kbuild, `install-extmod-build`, depmod, `kernel-install`, `readelf`, `objcopy`, and RPM debuginfo machinery.

## Integration Points
`mkspec` emits macro prelude and changelog around this template.

## Risks
Debuginfo handling differs for module compression, split debug, module signing, and RPM version behavior. Ghost file lists must match post-install side effects.

## Test/Build Signals
Successful RPM builds produce kernel, headers, optional devel, and optional debuginfo packages with valid `%files` manifests.

# Research: sources/linux/scripts/package/mkdebian

## Purpose
`mkdebian` generates a Debian packaging directory for the current kernel configuration.

## Important APIs/Data Structures
It supports `--need-source` and reads many environment variables, including `ARCH`, `SRCARCH`, `UTS_MACHINE`, `KERNELRELEASE`, `KCONFIG_CONFIG`, `KBUILD_DEBARCH`, `KDEB_PKGVERSION`, `KDEB_SOURCENAME`, `KDEB_CHANGELOG_DIST`, `DEBFULLNAME`, and `DEBEMAIL`.

## Control Flow
The script removes and recreates `debian/`, determines maintainer identity, optionally writes source-package quilt metadata, computes package version and Debian architecture, determines distribution, writes `debian/arch`, changelog, control stanzas, `rules.vars`, and copies static Debian helper files.

## Dependencies
It depends on Kbuild config files, `scripts/setlocalversion`, `scripts/build-version`, `dpkg-architecture`, optional `lsb_release`, and `gen-diff-patch`.

## Integration Points
It seeds the files consumed by `debian/rules` and debhelper for `bindeb-pkg` and source package flows.

## Risks
Architecture mapping is hardcoded and falls back to host architecture with a warning. Source package generation can omit untracked files unless the warning is heeded.

## Test/Build Signals
Successful generation produces `debian/control`, `debian/changelog`, `debian/rules`, `debian/rules.vars`, `debian/arch`, and optional source patch metadata.

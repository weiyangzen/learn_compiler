# Research: sources/linux/scripts/package/mkspec

## Purpose
`mkspec` generates an RPM spec file for the current kernel build.

## Important APIs/Data Structures
It accepts one output path. It emits macro definitions for development and debuginfo package enablement, `ARCH`, `KERNELRELEASE`, and `pkg_release`, then appends `scripts/package/kernel.spec` and a changelog.

## Control Flow
The script creates the output directory, redirects stdout to the target, checks config options for modules, debug info, module compression, split debug, and module signing, probes RPM version when needed, prints macro settings, concatenates the template, and appends user identity.

## Dependencies
It depends on `include/config/auto.conf`, RPM tooling for version probing, Git config or build identity env vars, hostname/id commands, and `scripts/build-version`.

## Integration Points
Kernel RPM package targets use this to materialize the final spec consumed by rpmbuild.

## Risks
Debuginfo behavior is conditional on RPM implementation details and module signing. Incorrect macro selection can silently omit debuginfo packages.

## Test/Build Signals
Successful output is a complete RPM spec with macro prelude and `%changelog`.

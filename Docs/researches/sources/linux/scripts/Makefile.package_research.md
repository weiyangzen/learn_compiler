# Research: sources/linux/scripts/Makefile.package

## Purpose
`Makefile.package` defines packaging targets for kernel source, binary packages, tarballs, module cpio archives, and perf source archives.

## Important APIs/data structures
It defines package phony targets for rpm, deb, snap, pacman, dir/tar variants, modules cpio, and perf tarballs. It uses `filechk_HEAD`, `cmd_archive`, `cmd_mkspec`, `cmd_debianize`, `cmd_tar`, `cmd_cpio`, and helper compression variables.

## Control flow
The file verifies a git repository, records HEAD, creates source archives with `git archive`, prepares RPM sources/specs, invokes `rpmbuild`, generates Debian metadata and orig tarballs, runs `dpkg-buildpackage`, creates snapcraft and pacman packaging inputs, builds install trees for tar packages, installs modules into a temporary cpio tree, and archives perf source with generated version metadata.

## Dependencies
It depends on git, package helper scripts under `scripts/package`, rpm/dpkg/snapcraft/makepkg tooling as selected, compression tools, config files, and the top-level kernel build.

## Integration points
Top-level `make *pkg` targets include this file to package the configured kernel tree or related source payloads.

## Risks
Packaging is highly environment-dependent. Source packaging requires a git repository; distro tools and compression selections must be installed. Some targets run clean/build/install commands as part of packaging.

## Test/build signals
Requested package targets should create archives or distro package outputs with expected names, and unsupported compression choices should fail with explicit messages.

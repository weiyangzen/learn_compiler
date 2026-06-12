# Research: sources/linux/scripts/install.sh

## Purpose
This shell script is the common kernel install dispatcher. It verifies build artifacts and delegates installation to a user, system, or architecture-specific install script.

## Important APIs/Data Structures
It relies on environment variables `KBUILD_IMAGE`, `System.map`, `INSTALL_PATH`, `INSTALLKERNEL`, `KERNELRELEASE`, `srctree`, and `SRCARCH`. Candidate installer paths include `$HOME/bin/$INSTALLKERNEL`, `/sbin/$INSTALLKERNEL`, and arch-local install scripts.

## Control Flow
With `set -e`, it first checks that `${KBUILD_IMAGE}` and `System.map` exist, creating `INSTALL_PATH` if needed. It then iterates over candidate executable install scripts and `exec`s the first match with arguments `version`, image, `System.map`, and install directory. If none exists, it prints an error and exits 1.

## Dependencies
It depends on POSIX shell behavior, the build having produced the kernel image and System.map, and optional external `installkernel` or arch install scripts.

## Integration Points
Invoked by `make install` or architecture install targets as the final handoff to platform installation policy.

## Risks
Missing build artifacts produce a clear error. The first executable candidate wins, so PATH-like precedence matters. `exec` replaces the script, leaving all actual install behavior to the delegate.

## Test/Build Signals
Signals are artifact existence checks, creation of install directory when needed, successful execution of a candidate install script, or `No install script found`.

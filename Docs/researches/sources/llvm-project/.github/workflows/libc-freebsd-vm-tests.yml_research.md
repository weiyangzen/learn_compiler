# Research: sources/llvm-project/.github/workflows/libc-freebsd-vm-tests.yml

## Purpose
Runs LLVM-libc overlay tests inside a FreeBSD virtual machine.

## Important APIs/data structures
A `build` job uses the `vmactions/freebsd-vm` action and runs configure, build, and test shell steps.

## Control flow
On libc PR changes, the VM is provisioned, dependencies are prepared in FreeBSD, CMake configures the overlay build, Ninja builds it, and tests are executed.

## Dependencies
Depends on the FreeBSD VM action, CMake, Ninja, and LLVM-libc source/runtime build scripts.

## Integration points
Extends libc precommit coverage to FreeBSD behavior that Linux/macOS/Windows runners cannot cover.

## Risks
VM boot time, package availability, and host/guest filesystem behavior can cause infra-sensitive failures.

## Test/build signals
CMake configure, Ninja build, and test step success are the signals.

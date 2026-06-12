# Research: sources/linux/scripts/dummy-tools/pahole

## Purpose
This script fakes the `pahole` tool for configuration probes. It prints a very high version string so Kconfig capability checks can assume modern BTF-related support.

## Important APIs/data structures
- The only behavior is `echo v99.99`.

## Control flow
There is no branching; every invocation prints `v99.99` and exits successfully.

## Dependencies
It depends only on `/bin/sh` and `echo`.

## Integration points
It participates in dummy-toolchain configuration flows where kernel options depend on `pahole` availability or version.

## Risks
It cannot generate BTF or inspect DWARF. Any real build step requiring `pahole` output will not be satisfied by this script.

## Test/build signals
The expected signal is version-detection logic treating `pahole` as present and new enough during configuration.

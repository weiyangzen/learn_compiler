# Research: sources/linux/arch/nios2/boot/install.sh

## Purpose
Implements the Nios II `make install` helper that rotates prior boot artifacts and copies the new kernel image and `System.map` into the install path.

## Important APIs/Data Structures
- external command `set`
- external command `mv`
- external command `cat`
- external command `cp`
- external command `sync`

## Control Flow
- The script exits on error, rotates prior `vmlinuz` and `System.map` files when present, copies the new image into place, then calls `sync` so boot artifacts are durable on disk.

## Dependencies
- External tool dependencies include `set`, `mv`, `cat`, `cp`, `sync`.

## Integration Points
- Writes boot artifacts into the install path expected by deployment tooling or bootloaders.

## Risks
- The script relies on text parsing and external command behavior, which makes it sensitive to quoting, fragment format drift, and path assumptions.

## Test/Build Signals
- The script has no self-test harness in-file; confidence comes from successful end-to-end config merge or install runs.

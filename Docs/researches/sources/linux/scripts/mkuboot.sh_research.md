# Research: sources/linux/scripts/mkuboot.sh

## Purpose
`mkuboot.sh` wraps U-Boot `mkimage` discovery and invocation for kernel builds.

## Important APIs/Data Structures
It accepts and forwards all arguments to `mkimage`. It first searches `${CROSS_COMPILE}mkimage`, then plain `mkimage`.

## Control Flow
The script resolves the executable with `type -path`, emits a warning and exits nonzero if missing, otherwise executes `mkimage "$@"`.

## Dependencies
It depends on Bash and U-Boot `mkimage` being installed for U-Boot image generation.

## Integration Points
Architecture Makefiles can call this helper so cross-toolchain-prefixed `mkimage` is preferred automatically.

## Risks
Failure to find `mkimage` is treated as exit status 1 while the message says images will not be built. Argument validation is entirely delegated to `mkimage`.

## Test/Build Signals
Successful builds produce whatever output file the forwarded `mkimage` arguments request. Missing tools print `"mkimage" command not found - U-Boot images will not be built`.

# Research: sources/linux/tools/testing/selftests/gpio/Makefile

## Purpose
Builds and registers GPIO selftest scripts and helper binaries.

## Important APIs/Data Structures
Declares test scripts for mockup, sim, aggregator, and cdev UAF; installs `gpio-mockup-sysfs.sh`; builds helper programs `gpio-mockup-cdev`, `gpio-chip-info`, `gpio-line-name`, and `gpio-cdev-uaf`.

## Control Flow
Sets CFLAGS with optimization, debug info, warnings, and kernel header includes, then delegates to `../lib.mk`.

## Dependencies
Requires kernel GPIO UAPI headers and kselftest infrastructure.

## Integration Points
Packages shell tests with C helpers consumed by those scripts.

## Risks
Scripts assume helpers are colocated through `$BASE_DIR`; install layout must preserve that.

## Test/Build Signals
Successful build emits all helper binaries; kselftest runs the listed shell scripts.

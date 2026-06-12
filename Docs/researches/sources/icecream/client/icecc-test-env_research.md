# Research: sources/icecream/client/icecc-test-env

## Purpose
This shell script is a post-build validator for toolchain environment tarballs. It extracts an environment into a temporary directory, determines whether it contains Clang or GCC, and checks that key binaries execute successfully under `chroot`.

## Important APIs/Data Structures
State is minimal: `TEST_DIR` tracks the extraction root, `QUIET` suppresses non-error output, and `REALPATH` gates symlink validation. `check_program()` is the core helper; it verifies executability, optionally ensures symlink targets remain inside the extracted environment, and runs the program via `chroot . <prog> ...`.

## Control Flow
The script parses `--help` and `--quiet`, requires a single toolchain archive argument, allocates a temp directory with `trap` cleanup, extracts the tarball, and infers Clang by checking for `/usr/bin/clang`. It then validates `/bin/true` plus a compiler-specific set of binaries: Clang environments check `clang` and `as`, while GCC environments check `gcc`, `g++`, `cc1`, `cc1plus`, and `as`, exiting with status `2` on any failure so callers can distinguish toolchain failure from `sudo` failure.

## Dependencies
It depends on `getopt`, `mktemp`, `tar`, `chroot`, and optionally `realpath`. Successful execution also requires enough privilege to use `chroot`, so many environments need `sudo`.

## Integration Points
This is an operational companion to `icecc-create-env.in`, not part of the runtime compilation path. It gives maintainers and CI a lightweight sanity check that an environment archive is internally self-contained before the daemon distributes or installs it.

## Risks
Passing the script only proves a narrow execution subset and explicitly does not guarantee remote builds will work. The symlink check is disabled when `realpath` is unavailable, and the wrapper note for Clang means `/usr/bin/gcc` and `/usr/bin/g++` may remain untested under sanitizer-enabled builds.

## Test/Build Signals
The file itself is a test harness and signals success/failure primarily through exit code `2` on environment errors. Printed diagnostics such as “Compiler is clang/gcc”, “missing or not executable”, and “failed to execute” give direct clues about packaging defects in the built archive.

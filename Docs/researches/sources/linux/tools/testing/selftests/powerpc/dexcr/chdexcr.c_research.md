# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/chdexcr.c

## Purpose
Command-line helper to change editable DEXCR aspect controls through `prctl(PR_PPC_SET_DEXCR)`.

## Important APIs/Data Structures
Uses `struct dexcr_aspect` entries from `dexcr.h`, helpers `die`, `help`, `opt_to_aspect`, `apply_option`, and `main` option parsing for aspect names and enable/disable modes.

## Control Flow
`main` parses requested aspect options, maps text to DEXCR aspect metadata, applies prctl set operations, and exits with diagnostics on invalid or unsupported requests.

## Dependencies
Depends on `dexcr.h`, `utils.h`, libc string/stdio helpers, errno, and PowerPC DEXCR prctl support.

## Integration Points
Built as a generated helper file for manual or scripted DEXCR state manipulation alongside tests.

## Risks
Tool behavior depends on kernel support and aspect editability; invalid user input must not be confused with unsupported hardware.

## Test/Build Signals
Build success creates `chdexcr`. Runtime success is zero exit after applying requested controls; failures print the specific unsupported or invalid option.

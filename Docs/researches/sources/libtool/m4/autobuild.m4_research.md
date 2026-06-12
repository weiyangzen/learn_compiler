# Research: sources/libtool/m4/autobuild.m4

## Purpose
This Autoconf macro file defines `AB_INIT`, a small configure-time helper that emits standardized "autobuild" metadata such as package, version, hostname, mode, and timestamp.

## Important APIs/Data Structures
- Autoconf macro:
  - `AC_DEFUN([AB_INIT], [...])`.
- Required configure prerequisites:
  - `AC_CANONICAL_BUILD`.
  - `AC_CANONICAL_HOST`.
- Shell/configure variables used or set:
  - `AB_PACKAGE`, `AB_VERSION`, `PACKAGE_NAME`, `PACKAGE`, `PACKAGE_VERSION`, `VERSION`, `hostname`, `date`.

## Control Flow
- `AB_INIT` first ensures canonical build and host triplets are available through `AC_REQUIRE`.
- It initializes `AB_PACKAGE` from `PACKAGE_NAME` or `PACKAGE` if not already set and prints it with `AC_MSG_NOTICE`.
- It initializes `AB_VERSION` from `PACKAGE_VERSION` or `VERSION` if not already set and prints it.
- It probes `hostname` with the shell `hostname` command and prints it if available.
- If the macro was invoked with an argument, it reports the autobuild mode.
- It computes a UTC timestamp with `TZ=UTC0 date +%Y%m%dT%H%M%SZ`, falls back to plain `date` on failure, and prints the chosen timestamp.

## Dependencies
- Autoconf M4 primitives: `AC_DEFUN`, `AC_REQUIRE`, `AC_MSG_NOTICE`, `ifelse`.
- Shell commands expected at configure time: `hostname`, `date`.
- Standard Autoconf package/version variables from the surrounding `configure.ac`.

## Integration Points
- Projects including this macro can call `AB_INIT([MODE])` from `configure.ac` to stamp configure logs or generated artifacts with consistent autobuild metadata.
- The macro sits in `sources/libtool/m4`, matching the standard libtool/autotools pattern of distributing reusable M4 macros with the package.

## Risks
- The macro trusts host shell commands and environment availability; missing or nonstandard `hostname`/`date` tools reduce the quality of emitted metadata.
- Output is informational only; there is no validation that `AB_PACKAGE` or `AB_VERSION` are semantically correct.
- Timestamp generation depends on shell behavior around `TZ=UTC0` and command substitution portability.

## Test/Build Signals
- The file header declares `serial 7`, which is the normal Autoconf macro versioning signal for update tracking.
- The macro emits `AC_MSG_NOTICE` lines, so its effect is visible directly in configure logs without needing runtime tests.

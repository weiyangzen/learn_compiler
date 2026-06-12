# Research: sources/linux/tools/testing/selftests/net/af_unix/Makefile

## Purpose
This Makefile builds the AF_UNIX selftest binaries in this directory: `diag_uid`, `msg_oob`, `scm_inq`, `scm_pidfd`, `scm_rights`, `so_peek_off`, `unix_connect`, and `unix_connreset`.

## Important APIs/Data Structures
It defines `top_srcdir`, includes `scripts/Makefile.compiler`, defines a local `cc-option` helper, extends `CFLAGS` with `$(KHDR_INCLUDES)`, `-Wall`, and optional `-Wflex-array-member-not-at-end`, then populates `TEST_GEN_PROGS`.

## Control Flow
The make logic first imports compiler feature detection, appends supported warning flags, declares generated programs, and includes `../../lib.mk` for normal kselftest build targets.

## Dependencies
It depends on kernel headers, the kselftest library make rules, and compiler support detection from the kernel source tree. The C tests depend on AF_UNIX, socket diagnostics, pidfd, and ancillary-message kernel support at runtime.

## Integration Points
This file is the directory-level bridge between the AF_UNIX C tests and the net selftest build tree. Each listed source maps directly to a binary name.

## Risks
Because all local tests share `CFLAGS`, warning-flag compatibility needs to remain guarded by `cc-option`. Removing `KHDR_INCLUDES` can make newer socket constants unavailable.

## Test/Build Signals
Build success produces one executable per `TEST_GEN_PROGS` entry. Runtime pass/fail comes from each program's kselftest harness output.

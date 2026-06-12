# Research: sources/linux/arch/s390/tools/gcc-thunk-extern.sh

## Purpose
Implements a narrow compiler capability probe for a specific s390 GCC thunk-extern configuration
that historically triggered section-type conflicts.

## Important APIs/Data Structures
The script’s main interface is its stdin-fed invocation of the compiler command supplied as `$@`.
The embedded C fragment defines `put_page()` in normal text and calls it from a cold `.init.text`
function to exercise the conflict case.

## Control Flow
Control flow is linear: emit the test program via a here-document, compile it with `-mindirect-
branch=thunk-extern`, `-mfunction-return=thunk-extern`, and related options, and rely on the
compiler exit status as the result. There is no output parsing or branching inside the script.

## Dependencies
Depends on a working shell and an s390 compiler toolchain that understands the tested flags. It is
also implicitly tied to GCC behavior because the comment cites the originating GCC testsuite case.

## Integration Points
Integration is with build-time feature detection rather than the kernel runtime. A higher-level
Makefile or Kconfig probe can use this script to decide whether a given compiler is safe for thunk-
extern configurations.

## Risks
The risk is narrow but real: the probe only checks one failure mode, so passing it does not prove
the full thunk-extern toolchain is correct. It is also compiler-version sensitive because it encodes
one historical regression signature.

## Test/Build Signals
The script itself is the test signal. Success means the compiler accepted the constructed case;
failure indicates the exact problematic configuration is still broken.

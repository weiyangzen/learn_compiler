# Research: sources/linux/tools/testing/selftests/liveupdate/luo_multi_session.c

## Purpose
This kexec selftest validates LUO preservation of multiple sessions across reboot, including empty sessions and sessions containing one or more preserved memfds. It expands the simple kexec test into a mixed-session lifecycle scenario.

## Important APIs/Data Structures
The file uses `luo_test_utils.h` helpers for LUO device/session operations, state tracking, memfd preservation, restoration, and session finish. It defines four test session names, three token/data pairs, and a separate state session with token `998`.

## Control Flow
Stage 1 creates the state file for stage 2, creates two empty sessions, creates one session with one memfd, creates another session with two memfds, then daemonizes after closing the LUO device. Stage 2 restores the state marker, retrieves all four sessions by name, verifies each preserved memfd by token and expected string, closes restored memfds, finishes every test session, finishes the state session, and reports success.

## Dependencies
The test requires the LUO device and ioctl ABI, memfd support, and a kexec environment that preserves LUO-held resources. It depends on the utility layer for error reporting, daemonization, mmap-based memfd content writing, and stage detection.

## Integration Points
This file is the multi-object end-to-end LUO regression test. It stresses the kernel driver's session namespace, empty-session retention, token lookup, and finalization paths after kexec.

## Risks
As with the simple kexec test, stage 1 leaves a persistent child to hold resources. Failure to finish all sessions can leave state that affects later runs. The test assumes fixed session names are unique in the LUO namespace; stale sessions from interrupted tests can force retrieval or creation failures.

## Test/Build Signals
A successful second-stage run prints `--- MULTI-SESSION KEXEC TEST PASSED ---`. Failures indicate lost sessions, lost memfd data, token retrieval errors, or finalization problems. Stage mismatches are explicitly reported by the shared harness.

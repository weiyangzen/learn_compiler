# Research: sources/linux/tools/testing/selftests/liveupdate/luo_kexec_simple.c

## Purpose
This file implements a two-stage LUO kexec selftest for one preserved session and one preserved memfd. It verifies that a session and its memfd survive a kexec reboot and can be retrieved and finalized afterward.

## Important APIs/Data Structures
The test relies entirely on helpers declared in `luo_test_utils.h`: `luo_test()`, `create_state_file()`, `luo_create_session()`, `create_and_preserve_memfd()`, `restore_and_read_stage()`, `luo_retrieve_session()`, `restore_and_verify_memfd()`, and `luo_session_finish()`. Constants define the test session name, memfd token/data, and a separate state-tracking session/token.

## Control Flow
`main()` delegates to `luo_test()`, which selects stage 1 or stage 2. Stage 1 creates a state memfd containing stage number 2, creates `test-session`, preserves a memfd with `TEST_MEMFD_DATA`, closes the LUO device, and daemonizes to pin resources while the user performs kexec. Stage 2 retrieves the state session, validates the stage marker, retrieves the test session, restores and verifies the memfd contents, then finishes both sessions.

## Dependencies
The test depends on `/dev/liveupdate`, the LUO ioctl ABI, memfd support, kexec preserving the LUO state, and the shared utility implementation. It also depends on manual or scripted orchestration to run the binary before and after reboot with the proper `--stage` argument.

## Integration Points
It is an end-to-end consumer of the LUO helpers and complements `liveupdate.c`, which only covers pre-reboot device behavior. The state session is an integration marker that lets the generic harness distinguish a fresh system from a post-kexec system.

## Risks
The test intentionally leaves a daemon child running after stage 1; cleanup depends on successful stage 2 finalization or external process management. A stale state session can cause a stage mismatch. The test validates one memfd and one session only, leaving multi-session interactions to the companion file.

## Test/Build Signals
Stage 1 should exit after forking the persistent child and printing that kexec may proceed. Stage 2 should print `--- SIMPLE KEXEC TEST PASSED ---`. Failures from helper calls are fatal kselftest failures with function and line context.

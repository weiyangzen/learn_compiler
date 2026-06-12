# Research: sources/llvm-project/libcxx/utils/adb_run.py

## Purpose
Runs libc++ test executables on Android devices through adb while syncing test directories and preserving usable stdout/stderr/exit semantics.

## Important APIs/Data Structures
REMOTE_BASE_DIR, run_adb_sync_command, sync_test_dir, build_env_arg, run_command, connect_to_job_limiter_server, main.

## Control Flow
main parses executor options, optionally connects to a job limiter socket, syncs execdir to a hashed remote directory, builds an adb shell script that sets env/PATH/OOM behavior and drops root to shell, then runs the command. It handles modern shell_v2 directly and legacy adb shell by embedding output/exit sentinels.

## Dependencies
Depends on adb, Android shell utilities, Python argparse/hashlib/socket/subprocess, and lit executor conventions for --execdir and command arguments.

## Integration Points
Used by Android libc++ test configurations from run-buildbot via LIBCXX_TEST_PARAMS executor=... to execute tests on emulators/devices.

## Risks
Remote chmods are broad but intentional for old Android. Legacy sentinel parsing can fail if output collides with markers. Concurrent adb pushes and root/shell transitions are platform-sensitive.

## Test/Build Signals
Signals are adb exit codes, parsed test stdout/stderr, sync failures, and Android CI check-cxx/check-cxxabi results.

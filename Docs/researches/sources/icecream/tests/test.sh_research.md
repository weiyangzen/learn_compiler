# Research: sources/icecream/tests/test.sh

## Purpose
This shell script is the top-level integration harness for Icecream's `tests/` area. It provisions a temporary scheduler plus one local and two remote `iceccd` daemons, runs compile and execution scenarios against `icecc` and `icerun`, validates behavior from logs and output artifacts, and exits nonzero on orchestration failures, behavioral regressions, or skipped-test policy violations in strict mode.

## Important APIs/Data Structures
- Positional inputs: `<install_prefix> <testdir>` followed by options such as `--builddir=`, `--valgrind`, `--strict`, and `--sudo`.
- Derived tool paths: `icecc`, `iceccd`, `icecc-scheduler`, `icecc-create-env`, `icecc-test-env`, `icerun`, and `wrapperdir`, all rooted under the installation prefix.
- Global state variables: `skipped_tests`, `chroot_disabled`, `flush_log_mark`, `last_reset_log_mark`, `last_section_log_mark`, plus PID variables like `scheduler_pid` and `remoteice1_pid`.
- Log segmentation helpers: `reset_logs`, `mark_logs`, `flush_logs`, `cat_log_last_mark`, and `cat_log_last_section` implement section-based log slicing by forcing daemons to emit explicit flush markers.
- Core orchestration functions:
  `check_compilers`, `start_iceccd`, `start_ice`, `start_only_daemon`, `stop_ice`, `wait_for_ice_startup_complete`, `run_ice`, `run_make_test`, and the various `*_test` scenario functions.
- Validation helpers: `compare_outputs`, `check_logs_for_generic_errors`, `check_log_error`, `check_log_message`, `check_log_message_count`, and `check_everything_is_idle`.

## Control Flow
The script parses options, sources `test-setup.sh`, resolves executable paths, sanitizes the environment, and chooses compilers via `check_compilers`. It then creates the test directory and drives the suite in phases.

Startup tests launch the scheduler and daemons through `start_ice`, which records PIDs, waits for readiness by polling logs, and detects whether remote chroot support is unavailable. Individual scenarios then call `run_ice` or higher-level wrappers such as `make_test`, `serialized_flto_test`, `icerun_serialize_test`, `symlink_wrapper_test`, `unhandled_environment_test`, `recursive_test`, `clangplugintest`, `debug_test`, `zero_local_jobs_test`, `ccache_test`, and `differentcompilerversiontest`.

`run_ice` is the main compile comparator. It optionally computes expected exit codes locally, resets logs, invokes `icecc`, renames produced outputs, flushes logs, asserts generic log cleanliness, checks whether work was local or remote as expected, and compares produced stderr/object outputs against local reference runs. Failures funnel into `abort_tests`, which dumps logs and exits.

The tail of the script executes scheduler-behavior scenarios, daemon-only `icerun` coverage, native build tests, skipped-test accounting, optional valgrind listener shutdown, and final summary printing. `strict` changes skipped tests from informational to fatal.

## Dependencies
- Shell/runtime tools: `bash`, `grep`, `sed`, `diff`, `make`, `expect`, `telnet`, `sleep`, `kill`, `setsid`, `sudo`, `whoami`, `seq`, and standard file utilities.
- Build/test files referenced indirectly: `test-setup.sh`, `Makefile.test`, `Makefile.flto`, `icerun-test.sh`, `plain.cpp`, and numerous logs in the temporary output directory.
- Icecream binaries under the install prefix and the protocol definition in `../services/comm.h`.
- Optional valgrind integration, including support for `--error-markers` probing and an external listener log.

## Integration Points
- Consumes the install tree produced by the project build, not just local source files, so it exercises packaged binaries and helper wrappers.
- Depends on `test-setup.sh` for additional environment initialization and likely for shared test variables such as log name sets.
- Validates interoperability among `icecc`, `iceccd`, `icecc-scheduler`, compiler wrappers, scheduler control port `8768`, and daemon scheduler ports `8767:8769`.
- Uses compiler-specific behavior to decide ignored/optional tests, especially around GCC vs. Clang diagnostics and options.
- Produces logs and artifacts under the caller-provided `testdir`, making it suitable for Automake `check` integration.

## Risks
- The script is stateful and large; global variables and implicit sequencing make it easy to introduce order-dependent failures.
- It hardcodes ports, log names, expected message fragments, and tool paths, so environmental drift can produce false negatives.
- Busy-wait loops in `wait_for_ice_startup_complete`, `flush_logs`, and `icerun_serialize_test` assume timely log flushing and process responsiveness; slow or overloaded systems may time out.
- `check_logs_for_generic_errors` relies on string matching rather than structured diagnostics, so log wording changes can break tests without real regressions.
- Chroot capability is treated as a feature gate; environments lacking it skip substantial remote coverage, which can mask regressions unless strict mode is used.

## Test/Build Signals
- Exit code `0` means all required scenarios passed; `1` is used for strict-mode skipped tests; `2` and `3` are abort/trap failure paths; `4` and `5` indicate setup/compiler detection issues.
- Positive signals include log entries like `scheduler ready`, `Connected to scheduler`, remote compilation completion messages, and scheduler algorithm banners.
- Negative signals include missing readiness lines, daemon/scheduler death, stderr/output diffs, generic log errors, valgrind findings, and inability to reach the scheduler control interface.
- The script explicitly prints skipped and ignored test groups, which is important for interpreting partial coverage on constrained systems.

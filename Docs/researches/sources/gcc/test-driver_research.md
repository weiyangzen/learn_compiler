# Research: sources/gcc/test-driver

**Purpose**

- Acts as an Automake-compatible wrapper for running a single test script and recording results in `.log` and `.trs` files.
- Normalizes exit codes into Automake result classes such as `PASS`, `FAIL`, `SKIP`, `XFAIL`, and `ERROR`.

**Important APIs/data structures**

- Required options: `--test-name`, `--log-file`, and `--trs-file`.
- Behavioral options: `--expect-failure`, `--color-tests`, `--enable-hard-errors`.
- Output metadata keys written to the `.trs` file: `:test-result:`, `:global-test-result:`, `:recheck:`, and `:copy-in-global-log:`.

**Control flow**

- Parses options, validates the mandatory fields, and enforces `set -u` for undefined-variable safety.
- Runs the target test command with stdout/stderr redirected to the log file.
- Optionally downgrades exit status `99` to ordinary failure when hard errors are disabled.
- Maps the final status and expected-failure flag to result classes, appends a summary line to the log, prints a console status line, and writes `.trs` metadata.

**Dependencies**

- Requires shell and the calling test script/program.
- Consumed by Automake's parallel test harness.

**Integration points**

- Sits between Automake-generated `make check` rules and individual test executables/scripts.
- The `.trs` format feeds higher-level test-summary aggregation.

**Risks**

- Exit-code conventions are strict; test scripts that do not follow Automake expectations can be misclassified.
- The wrapper deletes logs on signal traps, so interrupted runs lose partial output.

**Test/build signals**

- Produces one `.log` and one `.trs` file per test invocation plus a console `PASS`/`FAIL` line.
- Correct behavior is visible in both the log summary line and the metadata fields consumed by Automake.

# Research: sources/linux/tools/testing/selftests/mm/ksft_gup_test.sh

**Purpose:** This wrapper runs the get-user-pages test subset.

**Important APIs/data structures:** It only invokes `./run_vmtests.sh -t gup_test`; there are no local helpers.

**Control flow:** `sh -e` executes the common VM selftest driver for the `gup_test` target and returns its status.

**Dependencies:** Requires `run_vmtests.sh`, built GUP test binaries, debugfs or kernel interfaces needed by the target, and appropriate permissions.

**Integration points:** It is the per-target launch point for GUP benchmarks and validation tests in automated kselftest runs.

**Risks:** Missing debugfs, missing kernel GUP test support, or target renaming will surface through the delegated driver.

**Test/build signals:** All kselftest output and pass/skip/fail accounting come from `run_vmtests.sh -t gup_test`.

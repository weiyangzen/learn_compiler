# Research: sources/linux/tools/testing/selftests/mm/ksft_madv_populate.sh

**Purpose:** This wrapper runs the `madv_populate` mm selftest target.

**Important APIs/data structures:** It delegates directly to `./run_vmtests.sh -t madv_populate`.

**Control flow:** Under `sh -e`, the wrapper executes the common driver and propagates its exit code.

**Dependencies:** Requires the driver and tests that validate `MADV_POPULATE_READ` and `MADV_POPULATE_WRITE` behavior.

**Integration points:** It provides a per-feature entrypoint for madvise population coverage.

**Risks:** Kernel support and target naming are outside the script's control.

**Test/build signals:** The driver provides all kselftest reporting.

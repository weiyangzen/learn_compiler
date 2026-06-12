# Research: sources/linux/tools/testing/selftests/mm/ksft_migration.sh

**Purpose:** This wrapper selects page-migration tests from the mm selftest suite.

**Important APIs/data structures:** It contains only `./run_vmtests.sh -t migration`.

**Control flow:** `sh -e` executes the common VM test driver and propagates its result.

**Dependencies:** Requires migration test binaries and any NUMA, sysfs, or permission prerequisites managed by the driver.

**Integration points:** It provides a target-specific hook for migration testing in kselftest automation.

**Risks:** The wrapper cannot distinguish unsupported configurations from genuine failures; target code must handle that.

**Test/build signals:** Driver output and exit code for `migration` are the signals.

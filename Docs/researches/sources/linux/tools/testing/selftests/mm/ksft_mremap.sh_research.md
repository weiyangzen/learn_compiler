# Research: sources/linux/tools/testing/selftests/mm/ksft_mremap.sh

**Purpose:** This wrapper selects mremap-related tests.

**Important APIs/data structures:** It calls `./run_vmtests.sh -t mremap`.

**Control flow:** The script is a direct `sh -e` delegation to the common VM selftest driver.

**Dependencies:** Requires `run_vmtests.sh`, mremap test binaries, and any hugepage or userfaultfd prerequisites those tests require.

**Integration points:** It provides a named mremap target for kselftest runners.

**Risks:** All prerequisite handling is delegated; driver target changes directly affect behavior.

**Test/build signals:** Driver status for `mremap` is the final result.

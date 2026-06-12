# Research: sources/linux/tools/testing/selftests/mm/ksft_thp.sh

**Purpose:** This wrapper runs transparent huge page tests.

**Important APIs/data structures:** It delegates to `./run_vmtests.sh -t thp`.

**Control flow:** Under `sh -e`, the script passes through the common driver's status.

**Dependencies:** Requires THP-related test binaries and sysfs/kernel THP support.

**Integration points:** It exposes THP coverage independently for CI and manual testing.

**Risks:** THP tests often modify sysfs policy; this wrapper does not do setup or cleanup itself.

**Test/build signals:** The `thp` target output and exit code determine success.

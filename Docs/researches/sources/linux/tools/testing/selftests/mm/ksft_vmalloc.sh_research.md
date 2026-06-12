# Research: sources/linux/tools/testing/selftests/mm/ksft_vmalloc.sh

**Purpose:** This wrapper runs vmalloc tests through the mm selftest driver.

**Important APIs/data structures:** It invokes `./run_vmtests.sh -t vmalloc`.

**Control flow:** `sh -e` delegates to the common runner and returns its result.

**Dependencies:** Requires vmalloc target tests and any kernel debug or module support they need.

**Integration points:** It is the focused kselftest entrypoint for vmalloc coverage.

**Risks:** All real prerequisite handling is in the driver and target tests.

**Test/build signals:** The `vmalloc` target's exit code and logs determine success.

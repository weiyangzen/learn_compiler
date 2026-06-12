# Research: sources/linux/tools/testing/selftests/mm/ksft_mmap.sh

**Purpose:** This wrapper runs the mmap-related mm selftest target.

**Important APIs/data structures:** It delegates to `./run_vmtests.sh -t mmap`.

**Control flow:** `sh -e` executes the common driver and returns its status.

**Dependencies:** Requires `run_vmtests.sh` and mmap target tests.

**Integration points:** It gives CI and developers a focused mmap test entrypoint.

**Risks:** It also indirectly covers any tests the driver assigns to the `mmap` target; this file has no visibility into that list.

**Test/build signals:** The `mmap` target's output and exit code are authoritative.

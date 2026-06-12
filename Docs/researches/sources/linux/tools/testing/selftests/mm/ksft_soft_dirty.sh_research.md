# Research: sources/linux/tools/testing/selftests/mm/ksft_soft_dirty.sh

**Purpose:** This wrapper runs soft-dirty tracking tests.

**Important APIs/data structures:** It invokes `./run_vmtests.sh -t soft_dirty`.

**Control flow:** The wrapper delegates to the common runner and exits on any nonzero status.

**Dependencies:** Requires built soft-dirty tests and procfs/kernel support for soft-dirty tracking.

**Integration points:** It gives kselftest a focused soft-dirty entrypoint.

**Risks:** Procfs restrictions or unsupported kernel features must be handled by the target tests.

**Test/build signals:** The `soft_dirty` target supplies all result output.

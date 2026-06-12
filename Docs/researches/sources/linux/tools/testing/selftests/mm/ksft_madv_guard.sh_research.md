# Research: sources/linux/tools/testing/selftests/mm/ksft_madv_guard.sh

**Purpose:** This wrapper runs the madvise guard-region target.

**Important APIs/data structures:** It contains only `./run_vmtests.sh -t madv_guard`.

**Control flow:** The shell exits on driver failure and otherwise returns success.

**Dependencies:** Requires `run_vmtests.sh`, guard-region test binaries, and kernel support for the guard madvise ABI.

**Integration points:** It exposes guard-region tests as an independent mm selftest target.

**Risks:** Unsupported kernels or userfaultfd/pagemap restrictions are surfaced by the delegated target, not by this script.

**Test/build signals:** Output and status come from the `madv_guard` target.

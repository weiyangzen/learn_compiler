# Research: sources/linux/tools/testing/selftests/mm/ksft_process_mrelease.sh

**Purpose:** This wrapper selects process memory-release tests.

**Important APIs/data structures:** It calls `./run_vmtests.sh -t process_mrelease`.

**Control flow:** It directly delegates to the common VM selftest runner and exits on failure.

**Dependencies:** Requires the process_mrelease tests and kernel syscall/support expected by that target.

**Integration points:** It is the named entrypoint for process memory release coverage.

**Risks:** Unsupported kernels or permission issues are handled only by the delegated target.

**Test/build signals:** Driver results for `process_mrelease` are authoritative.

# Research: sources/linux/tools/testing/selftests/mm/ksft_pkey.sh

**Purpose:** This wrapper runs protection-key tests from the mm selftest suite.

**Important APIs/data structures:** It invokes `./run_vmtests.sh -t pkey`.

**Control flow:** The script delegates directly to the common runner under `sh -e`.

**Dependencies:** Requires pkey-capable hardware/kernel support or target skip handling, plus built pkey tests.

**Integration points:** It isolates pkey coverage for kselftest automation.

**Risks:** On unsupported architectures the target must skip cleanly; the wrapper has no architecture checks.

**Test/build signals:** The `pkey` driver's output and status are authoritative.

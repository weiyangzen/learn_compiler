# Research: sources/linux/tools/testing/selftests/mm/ksft_vma_merge.sh

**Purpose:** This wrapper runs VMA merge tests.

**Important APIs/data structures:** It delegates to `./run_vmtests.sh -t vma_merge`.

**Control flow:** The script directly executes the common VM test runner and propagates its exit status.

**Dependencies:** Requires the vma_merge target tests and matching kernel support for VMA merge behavior being validated.

**Integration points:** It provides a narrow entrypoint for VMA merge regression coverage.

**Risks:** The wrapper itself cannot detect target renames or unsupported kernel features.

**Test/build signals:** The `vma_merge` target owns output and pass/fail status.

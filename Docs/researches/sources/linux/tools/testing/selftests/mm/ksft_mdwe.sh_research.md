# Research: sources/linux/tools/testing/selftests/mm/ksft_mdwe.sh

**Purpose:** This wrapper selects the memory-deny-write-execute target.

**Important APIs/data structures:** It calls `./run_vmtests.sh -t mdwe`.

**Control flow:** The script is a `sh -e` one-shot delegation to the common runner.

**Dependencies:** Requires `run_vmtests.sh`, MDWE-related tests, and kernel support for the MDWE controls under test.

**Integration points:** It lets kselftest run MDWE coverage independently of other mm tests.

**Risks:** The wrapper has no local fallback for kernels without MDWE support; delegated tests must skip appropriately.

**Test/build signals:** Exit status and logs are inherited from target `mdwe`.

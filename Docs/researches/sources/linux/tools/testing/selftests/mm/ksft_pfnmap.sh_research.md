# Research: sources/linux/tools/testing/selftests/mm/ksft_pfnmap.sh

**Purpose:** This wrapper selects the PFNMAP mm selftest target.

**Important APIs/data structures:** Its single command is `./run_vmtests.sh -t pfnmap`.

**Control flow:** The common driver owns all execution; the wrapper propagates failure through `sh -e`.

**Dependencies:** Requires the driver and PFNMAP-specific tests and kernel support.

**Integration points:** It gives automated runs a focused PFNMAP entrypoint.

**Risks:** Target-level prerequisites and skip logic are outside the wrapper.

**Test/build signals:** The `pfnmap` target's result is the wrapper's result.

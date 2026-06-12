# Research: sources/linux/tools/testing/selftests/mm/ksft_ksm_numa.sh

**Purpose:** This wrapper runs NUMA-related KSM tests through the shared VM selftest runner.

**Important APIs/data structures:** It invokes `./run_vmtests.sh -t ksm_numa`.

**Control flow:** `sh -e` delegates to the driver and propagates the final status.

**Dependencies:** Requires the common driver, KSM NUMA tests, KSM support, and a system/kernel configuration where NUMA-specific behavior is meaningful or skippable.

**Integration points:** It separates KSM NUMA coverage from the general KSM target for CI selection.

**Risks:** On non-NUMA or restricted systems the delegated target may skip or fail; this wrapper does not preflight.

**Test/build signals:** The `ksm_numa` driver's result is the only signal.

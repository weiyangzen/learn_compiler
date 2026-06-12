# Research: sources/linux/tools/testing/selftests/mm/ksft_hmm.sh

**Purpose:** This wrapper selects the HMM selftest subset.

**Important APIs/data structures:** The only operation is `./run_vmtests.sh -t hmm`.

**Control flow:** With `sh -e`, it delegates execution to the common driver and exits on the driver's status.

**Dependencies:** Requires `run_vmtests.sh`, HMM test binaries, and kernel support such as the `test_hmm` module/device nodes used by the HMM tests.

**Integration points:** It integrates HMM tests into per-target kselftest execution.

**Risks:** Environment-sensitive HMM prerequisites are not checked here; failures and skips are produced by the target implementation.

**Test/build signals:** The wrapper's only signal is the driver output and exit code for target `hmm`.

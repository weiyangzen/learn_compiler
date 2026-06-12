# Research: sources/linux/tools/testing/selftests/mm/ksft_memory_failure.sh

**Purpose:** This wrapper runs memory-failure selftests from the common VM runner.

**Important APIs/data structures:** It passes `-t memory-failure` to `run_vmtests.sh`.

**Control flow:** The script runs the target under `sh -e` and returns the driver's status.

**Dependencies:** Requires the common driver and memory-failure tests, which may need privileged operations such as poisoning or soft-offline controls.

**Integration points:** It offers a dedicated entrypoint for memory error handling coverage.

**Risks:** Hardware-poison and soft-offline tests are configuration and privilege sensitive; this wrapper does not manage those prerequisites.

**Test/build signals:** Result reporting is delegated to the `memory-failure` target.

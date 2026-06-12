# Research: sources/linux/tools/testing/selftests/mm/ksft_hugevm.sh

**Purpose:** This wrapper selects the `hugevm` target from the common mm VM selftest runner.

**Important APIs/data structures:** The target selector `-t hugevm` is the only meaningful input.

**Control flow:** The script executes `./run_vmtests.sh -t hugevm` under `sh -e` and returns the driver's result.

**Dependencies:** Requires the common driver and any huge virtual-memory tests and prerequisites associated with the `hugevm` target.

**Integration points:** Provides a small target-specific command for kselftest orchestration.

**Risks:** No local validation exists; driver changes or unavailable target dependencies determine behavior.

**Test/build signals:** Driver output and exit code are the test signal.

# Research: sources/linux/tools/testing/selftests/mm/ksft_compaction.sh

**Purpose:** This kselftest wrapper selects the memory-compaction subset from the shared `run_vmtests.sh` driver.

**Important APIs/data structures:** The script has no internal data structures; its only command is `./run_vmtests.sh -t compaction`.

**Control flow:** `/bin/sh -e` executes the driver and exits immediately on any driver failure. All test selection, planning, environment checks, and result emission are delegated to `run_vmtests.sh`.

**Dependencies:** Requires execution from the mm selftests directory with `run_vmtests.sh` present and executable. It also depends on whatever binaries and privileges the `compaction` target requires.

**Integration points:** Provides a stable per-target entrypoint for kselftest runners that want compaction tests without invoking the full mm suite.

**Risks:** Because it is a thin wrapper, any change in `run_vmtests.sh` target naming or behavior directly changes this script's behavior.

**Test/build signals:** Exit status and output are wholly inherited from `run_vmtests.sh -t compaction`.

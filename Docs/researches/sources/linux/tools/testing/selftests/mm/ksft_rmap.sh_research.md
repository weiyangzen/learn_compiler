# Research: sources/linux/tools/testing/selftests/mm/ksft_rmap.sh

**Purpose:** This wrapper runs reverse-mapping tests in the mm suite.

**Important APIs/data structures:** It delegates to `./run_vmtests.sh -t rmap`.

**Control flow:** The script performs no local work beyond invoking the driver with `sh -e`.

**Dependencies:** Requires `run_vmtests.sh` and the rmap target tests.

**Integration points:** It exposes rmap coverage as an independent kselftest target.

**Risks:** The wrapper cannot validate target prerequisites; driver behavior fully determines outcome.

**Test/build signals:** Exit code and logs come from target `rmap`.

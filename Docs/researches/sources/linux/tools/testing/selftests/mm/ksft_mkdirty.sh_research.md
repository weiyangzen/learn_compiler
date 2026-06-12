# Research: sources/linux/tools/testing/selftests/mm/ksft_mkdirty.sh

**Purpose:** This wrapper runs the `mkdirty` target, which is the mm suite's selected dirty-bit/mark-dirty coverage.

**Important APIs/data structures:** The sole command is `./run_vmtests.sh -t mkdirty`.

**Control flow:** The script delegates all work to the common driver and exits on failure due to `sh -e`.

**Dependencies:** Requires `run_vmtests.sh` and the target's associated binaries or scripts.

**Integration points:** It exposes mark-dirty testing as a standalone kselftest entrypoint.

**Risks:** The file name is `mkdirty` while the target string is `mkdirty`; changing either side without coordination could break selection.

**Test/build signals:** The driver's `mkdirty` target supplies all results.

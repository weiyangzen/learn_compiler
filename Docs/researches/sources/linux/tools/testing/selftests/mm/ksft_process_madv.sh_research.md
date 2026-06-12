# Research: sources/linux/tools/testing/selftests/mm/ksft_process_madv.sh

**Purpose:** This wrapper is named for process madvise coverage but delegates to the `mmap` target in the common VM test runner.

**Important APIs/data structures:** The only command is `./run_vmtests.sh -t mmap`.

**Control flow:** `sh -e` runs the delegated target and propagates its status.

**Dependencies:** Requires `run_vmtests.sh` and whichever mmap/process-madvise tests the driver groups under `mmap`.

**Integration points:** It provides a compatibility entrypoint for process-madvise-related test selection while relying on the mmap target grouping.

**Risks:** The mismatch between script name and target string is easy to overlook. If process madvise tests move to another target, this wrapper may stop covering what its name implies.

**Test/build signals:** The `mmap` target's output and exit code determine success.

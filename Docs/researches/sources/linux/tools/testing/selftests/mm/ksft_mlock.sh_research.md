# Research: sources/linux/tools/testing/selftests/mm/ksft_mlock.sh

**Purpose:** This wrapper runs the memory-locking target from mm selftests.

**Important APIs/data structures:** It invokes `./run_vmtests.sh -t mlock`.

**Control flow:** The shell simply delegates and propagates exit status.

**Dependencies:** Requires common runner, mlock test binaries, and suitable `RLIMIT_MEMLOCK` or privileges as required by those tests.

**Integration points:** It isolates `mlock` coverage for automated or manual runs.

**Risks:** Environment limits may cause skips or failures in delegated tests; this wrapper does no setup.

**Test/build signals:** All pass/fail/skip accounting comes from target `mlock`.

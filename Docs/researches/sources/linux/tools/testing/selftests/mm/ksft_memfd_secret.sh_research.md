# Research: sources/linux/tools/testing/selftests/mm/ksft_memfd_secret.sh

**Purpose:** This wrapper runs the `memfd_secret` target in the mm selftest suite.

**Important APIs/data structures:** Its only operation is `./run_vmtests.sh -t memfd_secret`.

**Control flow:** The common runner performs all work; `sh -e` makes this script fail if the runner fails.

**Dependencies:** Requires `run_vmtests.sh`, built memfd secret tests, and kernel support for `memfd_secret`.

**Integration points:** It is the per-target command used by automation to isolate secret-memory tests.

**Risks:** Unsupported syscall/configuration and permissions are not detected locally.

**Test/build signals:** The delegated target owns kselftest output and exit status.

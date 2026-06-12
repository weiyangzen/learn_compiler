# Research: sources/linux/tools/testing/selftests/mm/ksft_cow.sh

**Purpose:** This wrapper runs the copy-on-write subset of mm selftests through the common VM test driver.

**Important APIs/data structures:** It contains no local functions or variables. The meaningful API is the target selector `-t cow` passed to `run_vmtests.sh`.

**Control flow:** The shell starts with `-e`, invokes `./run_vmtests.sh -t cow`, and propagates its exit status.

**Dependencies:** Requires the common driver, COW-related test binaries built by the mm selftest makefile, and any privileges or kernel features those tests need.

**Integration points:** It gives kselftest infrastructure and humans a named entrypoint for COW coverage.

**Risks:** The script cannot validate prerequisites itself; all skips and failures depend on the delegated target implementation.

**Test/build signals:** Successful completion means the driver's `cow` target completed successfully.

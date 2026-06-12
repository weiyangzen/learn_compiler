# Research: sources/linux/tools/testing/selftests/mm/ksft_pagemap.sh

**Purpose:** This wrapper runs pagemap-related tests.

**Important APIs/data structures:** It delegates to `./run_vmtests.sh -t pagemap`.

**Control flow:** `sh -e` makes the script a strict pass-through to the common VM test driver.

**Dependencies:** Requires pagemap target binaries and procfs interfaces such as `/proc/*/pagemap` as used by the delegated tests.

**Integration points:** It is the target-specific entrypoint for pagemap ABI and reporting coverage.

**Risks:** Pagemap access may be restricted by kernel policy or privileges; the wrapper does not inspect that.

**Test/build signals:** Results are emitted by the `pagemap` target.

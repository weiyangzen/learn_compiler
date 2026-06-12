# Research: sources/linux/tools/testing/selftests/mm/ksft_userfaultfd.sh

**Purpose:** This wrapper runs userfaultfd tests in the mm selftest suite.

**Important APIs/data structures:** It calls `./run_vmtests.sh -t userfaultfd`.

**Control flow:** The common driver handles all test execution; `sh -e` propagates failure.

**Dependencies:** Requires userfaultfd tests, kernel support, and policy/permissions that allow userfaultfd use or clean skips.

**Integration points:** It is the target-specific entrypoint for userfaultfd ABI coverage.

**Risks:** System policy can disable unprivileged userfaultfd, causing skips or failures in delegated tests.

**Test/build signals:** The `userfaultfd` target's kselftest reporting is authoritative.

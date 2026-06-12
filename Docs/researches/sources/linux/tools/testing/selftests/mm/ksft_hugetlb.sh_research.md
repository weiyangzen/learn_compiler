# Research: sources/linux/tools/testing/selftests/mm/ksft_hugetlb.sh

**Purpose:** This wrapper runs the HugeTLB subset of mm selftests.

**Important APIs/data structures:** It has no local state and invokes `./run_vmtests.sh -t hugetlb`.

**Control flow:** The `sh -e` wrapper calls the shared driver, which performs all test discovery, prerequisite handling, and result reporting for HugeTLB tests.

**Dependencies:** Requires the common driver, HugeTLB test binaries/scripts, configured huge pages, and often root or sysctl access depending on the delegated tests.

**Integration points:** It is a stable entrypoint for CI systems that run only HugeTLB coverage.

**Risks:** HugeTLB tests often mutate system state or require preallocated pages; this wrapper does not isolate or prepare those conditions.

**Test/build signals:** Exit status mirrors `run_vmtests.sh -t hugetlb`.

# Research: sources/linux/tools/testing/selftests/mm/ksft_ksm.sh

**Purpose:** This wrapper runs the KSM subset of mm selftests.

**Important APIs/data structures:** It delegates to `./run_vmtests.sh -t ksm`.

**Control flow:** The script exits on any failure from the common runner due to `sh -e`.

**Dependencies:** Requires `run_vmtests.sh`, KSM test binaries, and kernel KSM sysfs support.

**Integration points:** It is the named kselftest entrypoint for Kernel Samepage Merging coverage.

**Risks:** KSM sysfs state, permissions, and target availability are handled outside this wrapper.

**Test/build signals:** All pass/fail/skip reporting is inherited from the `ksm` target.

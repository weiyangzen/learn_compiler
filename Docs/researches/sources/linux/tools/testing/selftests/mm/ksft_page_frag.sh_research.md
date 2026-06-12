# Research: sources/linux/tools/testing/selftests/mm/ksft_page_frag.sh

**Purpose:** This wrapper runs the page-fragment mm selftest target.

**Important APIs/data structures:** The script invokes `./run_vmtests.sh -t page_frag`.

**Control flow:** It delegates to the common runner and exits on any nonzero status.

**Dependencies:** Requires the common runner and page-fragment target tests.

**Integration points:** It exposes page-fragment coverage as a single kselftest command.

**Risks:** No local validation exists; target availability and environment handling are external.

**Test/build signals:** The `page_frag` target's output and exit status are used.

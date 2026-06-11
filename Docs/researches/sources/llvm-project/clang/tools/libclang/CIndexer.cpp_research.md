# Research: sources/llvm-project/clang/tools/libclang/CIndexer.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexer.cpp`
- Purpose: implements `CIndexer` resource/toolchain path discovery and invocation logging for parse/completion operations.
- Important symbols: `CIndexer::getClangResourcesPath`, `getClangToolchainPath`, platform-specific path discovery helpers, `LibclangInvocationReporter` ctor/dtor.
- Dependencies: OS APIs (`dladdr`, Windows module APIs, AIX `loadquery`), Clang `GetResourcesPath`, LLVM filesystem/path/YAML/MD5 utilities.
- Integration role: central process-level support object for libclang configuration, especially resource discovery and optional emission of structured invocation metadata.
- Risks: resource-path discovery is platform-fragile and can fatal-error if no path is found; reporter writes temp files containing argument lists and unsaved-file hashes, so privacy/logging behavior depends on `InvocationEmissionPath`.
- Study notes: the reporter intentionally deletes its temp file in the destructor, implying it is for short-lived observation by an external consumer rather than archival logs.

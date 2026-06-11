# Research: sources/llvm-project/clang/tools/clang-installapi/ClangInstallAPI.cpp

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-installapi/ClangInstallAPI.cpp`
Purpose: top-level driver for generating/verifying TextAPI stubs from headers and optional binary dylibs. Important symbols/config: `runFrontend`, `run`, `clang_installapi_main`, `Options`, `InstallAPIContext`, `InstallAPIAction`, `Records`, `InterfaceFile`, and `TextAPIWriter::writeToStream`. Dependencies/integration: parses driver-style args, constructs overlay/in-memory filesystems, runs one frontend invocation per target and header type, then serializes combined results to TBD output. Risks/study notes: orchestration spans diagnostics, filesystem overlays, per-slice verification, and repeated synthetic input generation; failure handling is mostly `EXIT_FAILURE`-oriented, so this is a driver not a reusable library surface.

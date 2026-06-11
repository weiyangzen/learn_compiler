# Research: sources/llvm-project/clang/tools/clang-fuzzer/handle-cxx/handle_cxx.h

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/handle-cxx/handle_cxx.h`
Purpose: declares the generic source-compilation fuzz helper. Important symbols/config: `HandleCXX(const std::string&, const char *FileName, const std::vector<const char*>&)`. Dependencies/integration: shared contract for multiple fuzz harnesses. Risks/study notes: filename is part of the API because language mode and remapping depend on it.

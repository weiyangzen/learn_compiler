# Research: sources/llvm-project/clang/tools/clang-fuzzer/CMakeLists.txt

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/CMakeLists.txt`
Purpose: top-level build graph for several Clang/LLVM fuzzers, optional protobuf-mutator targets, helper libraries, and a dummy standalone main when libFuzzer is absent. Important symbols/config: `DUMMY_MAIN`, `CXX_FLAGS_NOFUZZ`, conditional `CLANG_ENABLE_PROTO_FUZZER`, generated protobuf sources, helper subdirs (`handle-cxx`, `handle-llvm`, `dictionary`, proto translators, init lib), and multiple executables. Dependencies/integration: central coordinator for plain byte fuzzers, protobuf-driven fuzzers, LLVM IR fuzzers, and shared helper libraries. Risks/study notes: build matrix is complex and highly conditional; many targets only exist when protobuf/libFuzzer support is available.

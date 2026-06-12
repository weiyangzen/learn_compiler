# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-expression-fuzzer/CMakeLists.txt

## Purpose
Defines the protobuf-mutator based fuzzer for LLDB's expression evaluator, gated by `CLANG_ENABLE_PROTO_FUZZER`.

## Important APIs/Data Structures
Key structures include the `CLANG_ENABLE_PROTO_FUZZER` guard, `add_llvm_fuzzer(lldb-expression-fuzzer ...)`, Protobuf discovery, `GOOGLE_PROTOBUF_NO_RTTI`, `ProtobufMutator`, Clang fuzzer include paths, links to `clangHandleCXX`, `clangCXXProto`, `clangProtoToCXX`, `liblldb`, and a run target that sets `LLDB_FUZZER_TARGET`.

## Control Flow
When enabled and target creation succeeds, CMake builds the harness and generated protobuf support, creates an artifact directory, compiles a simple C `main.out` as a real debug target, then defines `fuzz-lldb-expression` to run with that target and disabled input reduction.

## Dependencies
Depends on Protobuf, libprotobuf-mutator, Clang fuzzer components, LLVM fuzzing engine, liblldb, and a host `clang` command for creating the seed executable.

## Integration Points
Integrates LLDB expression evaluation with Clang's protobuf C++ expression generator, producing syntactically valid C-like expressions for evaluation in a launched process.

## Risks
The target is unavailable unless proto fuzzing is enabled and dependencies are present. The pre-build command assumes `clang` can compile and write `main.out`. Runtime depends on launching a local executable, which is heavier and more platform-sensitive than pure parser fuzzers.

## Test/Build Signals
Build signals are target creation under `CLANG_ENABLE_PROTO_FUZZER`, successful protobuf/mutator linkage, and creation of `main.out`. Runtime signals come from `fuzz-lldb-expression` artifacts and sanitizer failures.

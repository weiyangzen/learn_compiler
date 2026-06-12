# Research: sources/llvm-project/lldb/tools/lldb-fuzzer/lldb-dwarf-expression-fuzzer/CMakeLists.txt

## Purpose
Defines the libFuzzer target and run target for fuzzing DWARF expression evaluation.

## Important APIs/Data Structures
Uses `add_llvm_fuzzer(lldb-dwarf-expression-fuzzer EXCLUDE_FROM_ALL ...)`, adds include directories for the fuzzer root and LLDB source root, links LLDB core/expression/platform/type-system libraries plus `lldbFuzzerUtils`, creates an artifact directory, and defines `fuzz-lldb-dwarf-expression`.

## Control Flow
When the target exists, CMake wires include paths and libraries, creates `fuzzer-artifacts/dwarf-expression-artifacts`, and provides a custom run target with `-artifact_prefix=dwarf-expression-`.

## Dependencies
Depends on LLVM Support, LLDB Core, Clang expression parser/type system plugins, Linux platform plugin, and local fuzzer utils.

## Integration Points
Integrates the DWARF expression harness with the common fuzzer tree and ensures the plugins needed by expression evaluation are link-visible.

## Risks
Hard-coding the Linux platform plugin means portability depends on target availability. Missing plugin libraries or include paths will disable/fail the fuzzer target.

## Test/Build Signals
Build signals are `lldb-dwarf-expression-fuzzer` and `fuzz-lldb-dwarf-expression`; runtime findings appear in the dwarf-expression artifact directory.

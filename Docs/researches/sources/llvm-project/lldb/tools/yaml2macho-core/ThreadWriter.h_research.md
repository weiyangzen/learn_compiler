# Research: sources/llvm-project/lldb/tools/yaml2macho-core/ThreadWriter.h

## Purpose
Declares the thread-state load-command writer for YAML-generated Mach-O core files.

## Important APIs/data structures
The public API is `add_lc_threads(CoreSpec &spec, std::vector<std::vector<uint8_t>> &load_commands)`.

## Control flow
The header declares a single dispatcher that appends one byte-vector load command per thread to a caller-owned command list.

## Dependencies
Depends on `CoreSpec.h` and C++ vectors.

## Integration points
Integrated by `yaml2macho.cpp` during both sizing and final output passes, before memory segments and notes.

## Risks
The non-const `CoreSpec &` suggests mutation may occur, but the implementation only reads it. Callers receive no detailed diagnostics for unsupported register data.

## Test/build signals
Build signal is successful linkage with `ThreadWriter.cpp`; runtime signal is the correct number and shape of `LC_THREAD` commands.

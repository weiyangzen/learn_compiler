# Research: sources/llvm-project/lldb/unittests/DAP/Inputs/linux-x86_64.out.yaml

## Purpose
This YAML file is a serialized ELF64 Linux x86_64 executable used by DAP unit tests as the companion binary for `linux-x86_64.core.yaml`. The embedded source comment shows a small C program with a `rect` struct, `frame_area`, and `main`.

## Important APIs/data structures
The file uses LLVM test YAML for `!ELF` and includes ELF header, program headers, sections, symbol/debug information, and string/debug tables. The relevant source-level data includes `struct rect { double x, y, height, width; }` and a local `frame` initialized to `{5, 5, 25, 30}`.

## Control flow
The file is consumed as test data. Helpers call `TestFile::fromYamlFile`, write a temporary executable, create an LLDB target from that path, then load the companion core to inspect process state and variables.

## Dependencies
It depends on LLVM YAML-to-object test-file support, ELF parsing, DWARF/debug-info handling, and LLDB target support for Linux x86_64. It is registered as a DAP test input by `DAP/CMakeLists.txt`.

## Integration points
`TestBase::LoadCore` and `VariablesTest::LoadCore` use this binary to create a symbolized target before loading the minidump. Variable-storage tests depend on the debug info naming `rect`, `x`, `y`, `height`, `width`, and `frame`.

## Risks
The file is architecture-specific and may not work if the debugger lacks X86 target support. Debug-info or YAML schema changes can break materialization or alter variable layout expectations. The binary and core must remain synchronized.

## Test/build signals
Successful use of this file signals that YAML input registration, ELF materialization, target creation, and debug-info lookup work. Failures usually show up as missing input, target creation failure, unsupported architecture, or absent expected variables.

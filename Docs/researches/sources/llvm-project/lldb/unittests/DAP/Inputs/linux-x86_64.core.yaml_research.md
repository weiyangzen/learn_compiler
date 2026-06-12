# Research: sources/llvm-project/lldb/unittests/DAP/Inputs/linux-x86_64.core.yaml

## Purpose
This YAML file is a serialized Linux x86_64 minidump core used as deterministic test input for LLDB DAP unit tests. It represents a stopped process created from the companion `linux-x86_64.out.yaml` executable.

## Important APIs/data structures
The document uses LLVM test YAML for `!minidump` with streams such as `LLDBGenerated`, `SystemInfo`, `ModuleList`, `MiscInfo`, `ThreadList`, Linux CPU information, and memory/stack content. It encodes one AMD64 Linux process with modules including `/tmp/a.out`, loader, vdso, and libc.

## Control flow
The file is data, not executable code. Test helpers load it through `lldb_private::TestFile::fromYamlFile`, materialize it into a temporary core file, and pass that path to `SBTarget::LoadCore`.

## Dependencies
The input depends on LLVM's YAML object/minidump test-file support and on LLDB's Linux x86_64 core loading. It is paired with the executable YAML declared in `DAP/CMakeLists.txt`.

## Integration points
`TestBase::LoadCore`, `VariablesTest::LoadCore`, and the disconnect terminate-command test use this file to create a real stopped process state. Variable tests rely on the encoded frame containing a `rect` local with fields `x`, `y`, `height`, and `width`.

## Risks
The core includes architecture- and platform-specific data, so tests using it may skip or fail on builds without x86_64 target support. If the companion executable YAML changes without regenerating the core, symbol and variable expectations may drift.

## Test/build signals
Successful materialization and `LoadCore` calls signal that YAML input registration, minidump parsing, target support, and debug-info correlation all work. Failures usually appear as missing input, unsupported target, invalid core, or missing variables.

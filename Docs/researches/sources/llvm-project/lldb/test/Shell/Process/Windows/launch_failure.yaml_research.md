# Research: sources/llvm-project/lldb/test/Shell/Process/Windows/launch_failure.yaml

## Purpose
Test that we don't crash when the process fails to launch before reaching the initial stop. This test exe has a dependency on NonExistent.dll. It drives the LLDB shell-test path by running `yaml2obj %s -o %t.exe` and related commands.

## Important APIs/Data Structures
- YAML top-level records: `OptionalHeader, header, sections, symbols`.
- Architecture/header signal: `Machine:         IMAGE_FILE_MACHINE_AMD64`.
- Named records include `.text, .rdata`.
- Test entry points are shell substitutions and tools such as `%lldb, yaml2obj`.

## Control Flow
- The test flow is declarative: materialize the YAML into an object or executable, optionally transform it with LLVM utilities, then inspect it through LLDB-facing commands.
- There are 2 `RUN` commands and 1 `CHECK` expectations, so pass/fail is determined by matching LLDB or tool output against the embedded assertions.
- Lit gating lines constrain execution: `REQUIRES: system-windows; REQUIRES: native && target-x86_64`.

## Dependencies
- LLVM lit substitutions
- `yaml2obj` for object synthesis
- `lldb`
- `FileCheck`
- `%lldb`

## Integration Points
- Feeds process-launch or core-file tests that need a deterministic binary/core image without building one from source.
- The reportable behavior is not in the YAML itself but in how LLDB and LLVM tools interpret the encoded headers, sections, symbols, and debug records.

## Risks
- Because expected output is checked textually, harmless formatting changes in LLDB can break the test even when parser semantics remain correct.
- Offsets, sizes, virtual addresses, section characteristics, and string table indexes are tightly coupled; changing one field can invalidate the synthesized object.
- Platform or feature gating must stay aligned with the tools available in the lit environment.

## Test and Build Signals
- Primary build/test signal: run the file under lit so `yaml2obj %s -o %t.exe` and the subsequent `RUN` lines execute.
- Embedded assertions look for 1 checked output lines, including `error: unknown error`.
- Configuration signals: `REQUIRES: system-windows; REQUIRES: native && target-x86_64`.

# Research: sources/llvm-project/lld/test/ELF/help.s
## Purpose
This file checks LLD ELF command-line help output for option visibility and formatting.

## Important APIs/Data Structures
- The observable interface is the `ld.lld --help` text, including option names, aliases, and feature descriptions matched by FileCheck.
- Target coverage in this file is ELF target selected by the test fixture.

## Control Flow
- The lit flow links them with `ld.lld` under the tested options.
- Representative commands: `ld.lld --help 2>&1 | FileCheck %s`.
- Validation uses `FileCheck`.

## Dependencies
- tools `ld.lld`, `FileCheck`

## Integration Points
- This is a lit-level integration test of the driver option table and help renderer rather than linker output sections.
- The file serves as a small end-to-end contract between test input generation, LLD, and LLVM inspection tools.

## Risks
- Help text changes can accidentally hide supported options, document removed behavior, or diverge between aliases used by build systems.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 1 RUN line(s), 4 CHECK-related line(s), and 5 total source lines.
- Primary validation tools: `FileCheck`.
- A successful link plus matching inspection output is the main build signal.

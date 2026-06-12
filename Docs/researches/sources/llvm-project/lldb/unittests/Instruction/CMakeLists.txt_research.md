# Research: sources/llvm-project/lldb/unittests/Instruction/CMakeLists.txt

## Purpose
Defines LLDB instruction-emulator unit-test targets and conditionally registers RISCV unwind-emulation tests only when the RISCV LLVM target is enabled.

## Important APIs and Data Structures
`add_lldb_unittest`, `LLVM_TARGETS_TO_BUILD`, `LINK_COMPONENTS`, and `LINK_LIBS` for instruction, disassembler, unwind, target, and process utility plugins.

Parsed source signals:
- Includes: No C/C++ includes; this file is CMake build metadata.
- Local classes/structs: No local classes or structs.
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `EmulatorTests`, `RISCVEmulatorTests`

## Control Flow
The main `EmulatorTests` target includes ARM, ARM64, LoongArch, and RISCV emulator tests. A guarded `RISCVEmulatorTests` target adds `TestRiscvInstEmulation.cpp` when RISCV backend support is present.

The file has 39 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: No C/C++ includes; this file is CMake build metadata.

Build-level dependencies visible from this file are: `EmulatorTests`, `RISCVEmulatorTests`

## Integration Points
Bridges architecture-specific emulator source files to LLDB's unit-test build and plugin link graph.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Missing target guards or link libraries can break buildbots that do not enable all LLVM backends.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
CMake target names are `EmulatorTests` and conditionally `RISCVEmulatorTests`.

Primary verification signal from this file: `EmulatorTests`, `RISCVEmulatorTests`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.

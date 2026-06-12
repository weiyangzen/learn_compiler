# Research: sources/llvm-project/lldb/test/API/riscv/disassembler/TestDisassembler.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Tests that LLDB can correctly set up a disassembler using extensions from the .riscv.attributes section."

## Important APIs/Data Structures
- `TestDisassembler` derives from `TestBase` and defines test entry points `test_without_riscv_attributes`, `test_with_riscv_attributes`, `test_conflicting_extensions`.
- Important API calls and harness hooks seen in the file include `self.dbg.CreateTarget`, `self.expect`, `self.res.GetOutput`.
- Decorators constrain execution or expected outcomes: `skipIfLLVMTargetMissing('RISCV')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`, `os`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/riscv/disassembler` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `yaml2obj` generated object files, tying the test to LLVM object-file fixture synthesis.
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_without_riscv_attributes`, `test_with_riscv_attributes`, `test_conflicting_extensions`.
- Assertions look for scenario-specific strings or state such as `Tests disassembly of a riscv binary with the .riscv.attributes.`, `The .riscv.attributes section contains an invalid RISC-V arch string`.

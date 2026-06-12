# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/unwind-plan-dwarf-dump.s

## Purpose
Minimal assembly fixture for dumping a DWARF-derived unwind plan containing raw CFI escape directives.

## Important APIs/Data Structures
Defines `main` with `.cfi_escape` directives and a simple `movl $47, %eax; ret` body.

## Control Flow
Parent tests assemble the function and ask LLDB to dump the unwind plan, checking that the custom CFI bytes are interpreted as expected.

## Dependencies
Depends on assembler support for `.cfi_escape` and LLDB unwind-plan dump commands.

## Integration Points
Targets LLDB diagnostics/reporting for DWARF unwind plans rather than runtime execution complexity.

## Risks
CFI byte encodings are compact and fragile; changing them changes the decoded unwind plan.

## Test/Build Signals
No local RUN lines; parent tests provide the dump command and FileCheck assertions.

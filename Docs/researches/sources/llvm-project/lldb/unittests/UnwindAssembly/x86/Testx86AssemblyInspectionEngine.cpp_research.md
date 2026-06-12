# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/x86/Testx86AssemblyInspectionEngine.cpp

## Purpose
This large unit test validates x86 and i386 unwind-plan synthesis from raw instruction bytes using `x86AssemblyInspectionEngine`.

## Important APIs/Data Structures
The file defines LLDB register-name tables and enum values for x86_64 and i386, factory helpers `Getx86_64Inspector` and `Geti386Inspector`, and an `operator<<` for `UnwindPlan::Row::FAValue`. Tests use `AddressRange`, `UnwindPlan`, row CFA/AFA values, and `AbstractRegisterLocation`.

## Control Flow
The fixture initializes LLVM target/disassembly support. Tests construct byte arrays for prologues, epilogues, stack adjustment instructions, pushes, pops, calls, spills, stack realignment, returns, and junk bytes. Each test asks the engine to derive or augment an unwind plan and checks CFA base register, offsets, saved-register locations, row offsets, and valid-at-all-instructions flags.

## Dependencies
Dependencies include `Plugins/UnwindAssembly/x86/x86AssemblyInspectionEngine.h`, LLDB address/unwind/arch utilities, `StreamString`, LLVM target initialization, standard containers, and GoogleTest.

## Integration Points
This is a regression suite for LLDB's fallback x86 unwinder when compiler unwind metadata is missing or incomplete. It covers both non-call-site plan creation and call-site plan augmentation.

## Risks
The tests are tightly coupled to exact machine-code encodings and row offsets. Some comments document known limitations, such as augmentation not fully tracking restored registers. The broad coverage also makes changes in x86 instruction classification highly visible.

## Test/Build Signals
Failures indicate regressions in x86/i386 disassembly, push/pop modeling, CFA arithmetic, epilogue detection, call-next-instruction handling, saved-register spills, stack realignment, return detection, or mid-function epilogue state restoration.

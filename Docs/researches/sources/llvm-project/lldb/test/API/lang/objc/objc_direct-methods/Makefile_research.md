# Research: sources/llvm-project/lldb/test/API/lang/objc/objc_direct-methods/Makefile

## Purpose
- Build recipe for LLDB API test directory `sources/llvm-project/lldb/test/API/lang/objc/objc_direct-methods`.
- Selects fixture source inputs via `OBJC_SOURCES := main.m`.
- Records link requirements such as `LD_EXTRAS := -lobjc -framework Foundation`.

## Important APIs and Data Structures
- Make variable `OBJC_SOURCES := main.m`.
- Make variable `LD_EXTRAS := -lobjc -framework Foundation`.
- Make variable `USE_SYSTEM_STDLIB := 1`.
- Includes shared rule file `Makefile.rules`.

## Control Flow
- The LLDB test harness invokes this Makefile through `self.build()` from the companion Python test.
- Local variables are evaluated first, then common `Makefile.rules` supplies compiler, linker, and cleanup targets.

## Dependencies
- Depends on the named local source fixture(s) being present in the same directory.
- Depends on Objective-C runtime/framework linker availability implied by `LD_EXTRAS`.
- Depends on the LLDB test-suite shared make rules.

## Integration Points
- Consumed indirectly by LLDB Python tests through the test-suite build abstraction rather than run as a standalone product.
- Selects Objective-C compilation for runtime-focused tests.

## Risks
- Missing SDK frameworks, changed compiler defaults, or absent local fixture sources can break the companion test before debugger assertions run.

## Test and Build Signals
- File has 5 line(s) and should be validated by building its directory's LLDB API test.
- Build variables present: `OBJC_SOURCES, LD_EXTRAS, USE_SYSTEM_STDLIB`.

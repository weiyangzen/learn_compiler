# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc/Makefile

## Purpose
- This file defines the build recipe for the adjacent Objective-C/CoreFoundation data formatter behavior API test fixture.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Build variables: `OBJC_SOURCES := main.m`, `CFLAGS_EXTRAS := -w -Wno-error=incompatible-pointer-types`, `LD_EXTRAS := -framework Foundation`.
- Included make fragments: `include Makefile.rules`.

## Control Flow
- Make evaluation assigns local source/language flags, then delegates actual build rules to the included LLDB test make fragment.

## Dependencies
- C compiler inputs; Objective-C/Objective-C++ runtime and frameworks.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-objc`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated by `self.build()` in the Python API test, which relies on these variables to choose sources and language flags.

## Risks
- Apple framework/runtime availability controls whether the fixture can build.

## test/build signals
- Build signal is successful evaluation of local variables followed by included `Makefile.rules`; notable assignments are `OBJC_SOURCES := main.m`, `CFLAGS_EXTRAS := -w -Wno-error=incompatible-pointer-types`, `LD_EXTRAS := -framework Foundation`.

# Research: sources/llvm-project/lldb/test/API/lang/cpp/incomplete-types/Makefile

## Purpose
- Build recipe for the `incomplete-types` LLDB C++ API fixture.
- Configures local compiler/linker variables used by the shared LLDB test Makefile machinery.

## Important APIs and Data Structures
- Build variables: `CXX_SOURCES := length.cpp a.o main.o`, `EXE := nolimit`, `EXE=../limit CXX_SOURCES="length.cpp ../a.o ../main.o" \`, `CFLAGS_EXTRAS=-flimit-debug-info NO_LIMIT_DEBUG_INFO_FLAGS=""`.
- Includes shared make logic via `include Makefile.rules`.
- Local rules/targets: `all: limit nolimit`, `a.o: CFLAGS = $(CFLAGS_NO_DEBUG)`, `main.o: NO_LIMIT_DEBUG_INFO_FLAGS = ""`, `main.o: CFLAGS_EXTRAS = -flimit-debug-info`, `limit: a.o main.o`.

## Control Flow
- The LLDB test runner invokes this Makefile to compile fixture sources, apply C++ standard flags, and produce the executable or libraries consumed by the Python test.
- After local variables are set, included shared rules provide the common build targets.

## Dependencies
- Depends on shared included make fragments named in the file.
- Companion listed fixture files: `main.cpp`, `length.cpp`, `length.h`, `TestCppIncompleteTypes.py`, `a.cpp`, `a.h`.

## Integration Points
- Serves as the build integration point between LLDB API Python tests and the C++ source fixture.

## Risks
- Incorrect `CXX_SOURCES`, `CXXFLAGS`, module flags, or shared-library variables can make the Python test fail before debugger assertions execute.

## Test and Build Signals
- A successful build of this directory is the main signal; failures surface as LLDB API test setup/build errors.

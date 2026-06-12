# Research: sources/linux/tools/perf/tests/pe-file.c

## Purpose
Provides the tiny source program used to build the PE/COFF fixture consumed by the PE parsing test.

## Important APIs/Data Structures
The only API surface is `int main(int argc, char const *argv[])`, which returns zero. The file-level comments document the MinGW and objcopy commands used to create `pe-file.exe` and `pe-file.exe.debug`.

## Control Flow
There is no runtime control flow beyond entering `main()` and returning success. The meaningful flow is external: compile as a Windows executable, split debug information, strip the executable, and add a GNU debuglink.

## Dependencies
Fixture generation depends on `x86_64-w64-mingw32-gcc` and `x86_64-w64-mingw32-objcopy` with build-id/debuglink support. The source itself has no includes.

## Integration Points
Integrates with `pe-file-parsing.c` by defining the `main` symbol that the BFD loader later searches for in the debug file.

## Risks
Changing the source or build flags changes the PE build ID and can break the hard-coded expectation in the parser test. Because the source is trivial, it does not exercise complex PE symbol layouts.

## Test/Build Signals
A successful fixture build produces an executable and `.debug` companion; the downstream test is the actual pass/fail signal for this file.

# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-synth/main.cpp

## Purpose
This source file is the debuggee fixture for the LLDB API test directory `data-formatter/data-formatter-synth`. It defines small types, values, and breakpoint locations that let the companion test inspect debugger formatting or runtime behavior.
It has 77 lines and sits beside these listed files: `TestDataFormatterSynth.py, main.cpp`.

## Important APIs and Data Structures
- Includes: `stdint.h`, `stdio.h`, `stdlib.h`
- Declared types/aliases: `BagOfBags`, `BagOfFloats`, `BagOfInts`, `EmptyStruct`, `Plenty`
- Functions detected: `BagOfInts(int X) : x(X), y(X+1), z(X+2)`, `BagOfFloats(float X) : x(X+0.334), y(X+0.500), z(X+0.667)`, `BagOfBags() : x('E'), y('B'), z(1.1), q(20.11)`, `Plenty(int N, bool flagA, bool flagB) : some_values(new BagOfInts(N)), array(new int...)`, `main(int argc, const char * argv[])`
- Debugger-visible local/global value names include `array_size`, `bitfield`, `j`, `x`, `y`, `z`
- Breakpoint/comment markers: `plenty_of_stuff.bitfield = 0x11; // Set break point at this line.`

## Control Flow
- The debuggee starts at or exposes `BagOfInts(int X) : x(X), y(X+1), z(X+2)`, `BagOfFloats(float X) : x(X+0.334), y(X+0.500), z(X+0.667)`, `BagOfBags() : x('E'), y('B'), z(1.1), q(20.11)`, `Plenty(int N, bool flagA, bool flagB) : some_values(new BagOfInts(N)), array(new int...)`, `main(int argc, const char * argv[])`, with the test stopping at annotated lines or function boundaries.
- Breakpoint markers guide the Python test to pause after values are initialized: `plenty_of_stuff.bitfield = 0x11; // Set break point at this line.`.
- The fixture includes explicit object/lifetime setup so LLDB can inspect pointers, Objective-C objects, or allocated values while stopped.

## Dependencies
- Compile-time includes are `stdint.h`, `stdio.h`, `stdlib.h`.

## Integration Points
- Compiled or loaded as the inferior program for the adjacent API test.
- Source comments provide stable locations used by `lldbutil.run_to_source_breakpoint` or equivalent breakpoint setup.

## Risks
- Small fixture changes can move breakpoint lines, optimize away locals, or alter type names that formatter assertions depend on.

## Test and Build Signals
- Breakpoint/test markers present: `plenty_of_stuff.bitfield = 0x11; // Set break point at this line.`.
- The principal build signal is successful compilation with debug info so LLDB can see the declared locals/types.

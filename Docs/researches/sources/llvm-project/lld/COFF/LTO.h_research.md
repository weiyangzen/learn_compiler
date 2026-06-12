# Research: sources/llvm-project/lld/COFF/LTO.h

## Purpose
`LTO.h` declares the COFF LTO compilation facade used to compile LLVM bitcode inputs into COFF object files during linking.

## Important APIs and Data Structures
`BitcodeCompiler` exposes a constructor from `COFFLinkerContext`, destructor, `add(BitcodeFile &)`, `compile()`, and `setBitcodeLibFuncs`. Private state includes the LLVM LTO object, output buffers, memory buffers, filenames, optional index file, ThinLTO index tracking set, and context reference.

## Control Flow
Clients create one compiler, add each selected `BitcodeFile`, optionally set bitcode library functions, then call `compile` to get generated `InputFile *` objects. Private helpers compute ThinLTO output names and create LLVM LTO config.

## Dependencies
The header forward-declares LLVM LTO types and COFF input/context types, and includes dense sets, small strings, raw streams, and standard memory/vector facilities.

## Integration Points
This class is the narrow interface between COFF symbol resolution and LLVM LTO code generation. Generated objects are fed back to the same `InputFile` abstraction used by native COFF inputs.

## Risks
The compiler owns buffers whose lifetimes must outlive returned object parsing. The interface hides many configuration details in `COFFLinkerContext`, so context consistency is essential before construction and compilation.

## Test and Build Signals
Build failures generally indicate LLVM LTO type or ownership changes. Behavioral coverage belongs to LTO and ThinLTO linker tests.


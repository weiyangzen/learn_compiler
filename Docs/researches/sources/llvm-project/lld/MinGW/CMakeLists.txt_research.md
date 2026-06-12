# Research: sources/llvm-project/lld/MinGW/CMakeLists.txt

## Purpose
Builds the MinGW frontend library and generates its option parser table.

## Important APIs/Data Structures
Uses `LLVM_TARGET_DEFINITIONS Options.td`, `tablegen(LLVM Options.inc -gen-opt-parser-defs)`, `add_public_tablegen_target(MinGWOptionsTableGen)`, and `add_lld_library(lldMinGW ...)`.

## Control Flow
CMake first generates `Options.inc` from `Options.td`, then compiles `Driver.cpp` into `lldMinGW` with LLVM Option/Support/TargetParser components and links it against `lldCOFF` and `lldCommon`.

## Dependencies
Depends on LLVM TableGen, the LLD CMake helper macros, `Options.td`, `Driver.cpp`, `lldCOFF`, `lldCommon`, and `intrinsics_gen`.

## Integration Points
Connects the GNU/MinGW command-line wrapper to the shared COFF linker implementation and to the larger LLD build/export graph.

## Risks
If dependencies or TableGen target names drift, incremental builds may fail or link against a stale option table. The library must link COFF because the MinGW driver delegates final linking to it.

## Test/Build Signals
Build signal is successful generation of `Options.inc` and `lldMinGW`. MinGW lit tests and any `lld -flavor gnu` MinGW invocation validate the produced frontend.

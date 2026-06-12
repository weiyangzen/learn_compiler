# Research: sources/llvm-project/bolt/tools/heatmap/CMakeLists.txt

## Purpose
This CMake file builds the `llvm-bolt-heatmap` profile visualization tool.

## Important APIs/data structures
It sets target link components, declares the tool with `add_bolt_tool`, links `LLVMBOLTProfile`, `LLVMBOLTRewrite`, and `LLVMBOLTUtils`, and adds it to the `bolt` target dependency list.

## Control flow
CMake configures link components, builds `heatmap.cpp`, links private libraries, and wires the target into the BOLT umbrella build.

## Dependencies
It depends on configured BOLT targets, LLVM MC/object/support components, and BOLT profile/rewrite/util libraries.

## Integration points
The tool is included as one of the BOLT tools subdirectories and is built alongside the main driver.

## Risks
Heatmap mode uses rewrite infrastructure even though it emits visualization; missing rewrite linkage breaks the tool.

## Test/build signals
Successful build produces `llvm-bolt-heatmap` and includes it in `bolt`.

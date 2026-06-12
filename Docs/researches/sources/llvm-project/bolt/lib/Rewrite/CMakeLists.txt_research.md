# Research: sources/llvm-project/bolt/lib/Rewrite/CMakeLists.txt

## Purpose
`CMakeLists.txt` defines the `LLVMBOLTRewrite` library target. It declares the LLVM components needed by the rewrite layer, lists all rewrite implementation sources, configures the target as a non-exported LLVM library that does not link the LLVM dylib, and wires BOLT and target-specific dependencies.

## Important APIs/Data Structures
The main CMake constructs are `set(LLVM_LINK_COMPONENTS ...)`, `add_llvm_library(LLVMBOLTRewrite ...)`, `target_link_libraries`, and a `foreach` loop over `BOLT_TARGETS_TO_BUILD`. The source list includes `BinaryPassManager.cpp`, `BoltDiff.cpp`, `BuildIDRewriter.cpp`, debug info rewriting, linker/memory-manager implementations, platform rewrite instances, metadata managers/rewriters, pseudo-probe, rseq, SDT, and GNU property support.

## Control Flow
CMake first sets LLVM component dependencies such as Core, MC, Object, Support, DWARF linker components, AsmPrinter, and TargetParser. It then creates `LLVMBOLTRewrite` from the listed sources with `NO_EXPORT` and `DISABLE_LLVM_LINK_LLVM_DYLIB`, linking pthread support. The target links privately against core BOLT libraries: Core, Passes, Profile, RuntimeLibs, and Utils. For each configured BOLT target, it links `LLVMBOLTTarget${tgt}`, uppercases the target name, and adds an `${UPPER}_AVAILABLE` compile definition.

## Dependencies
This build file depends on LLVM's CMake macros, the `LLVM_LINK_COMPONENTS` convention, `BOLT_TARGETS_TO_BUILD`, `${LLVM_PTHREAD_LIB}`, and the existence of all listed BOLT rewrite source files and private BOLT/target libraries.

## Integration Points
The library is the build aggregation point for the rewrite subsystem used by BOLT tools. It connects profile handling, passes, runtime libraries, target backends, metadata rewriting, executable emission, and platform-specific rewrite instances into one linkable component.

## Risks
Missing a source file or dependency can cause unresolved symbols only at link time. Target-specific compile definitions must match code guarded by `${UPPER}_AVAILABLE`. The library disables linking against the LLVM dylib, so component and private library declarations must stay complete. Adding rewrite files elsewhere requires updating this list.

## Test/Build Signals
The primary signal is a successful CMake configure and build of `LLVMBOLTRewrite` for each requested BOLT target. Useful checks include builds with one target and multiple targets, verifying target-specific definitions are emitted, and link tests for tools that consume rewrite functionality such as BOLT and boltdiff.

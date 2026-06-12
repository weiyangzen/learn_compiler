# Research: sources/llvm-project/flang/lib/Optimizer/Passes/CommandLineOpts.cpp

## Purpose

`CommandLineOpts.cpp` defines hidden shared LLVM command-line options used to configure or disable Flang optimizer and codegen passes, especially in test tools and debugging workflows.

## Important APIs and Data Structures

- Macros `DisableOption` and `EnableOption` define hidden `llvm::cl::opt<bool>` flags with consistent names.
- Allocation options include `dynamicArrayStackToHeapAllocation` and `arrayStackAllocationThreshold`.
- Codegen options include `ignoreMissingTypeDescriptors`, `skipExternalRttiDefinition`, `defaultOptLevel`, and `noDebugInfo`.
- Pass toggles include disabling CFG conversion, array value copy, memory allocation optimization, alias tags, codegen rewrite, target rewrite, debug info, FIR-to-LLVM, LLVM translation, boxed procedure rewrite, external name conversion, and compiler-generated-name conversion.
- Enabling toggles include LICM, safe trampoline, and constant argument globalization.
- `useOldAliasTags` selects the legacy unified TBAA tree behavior.

## Control Flow

The file has static/global initialization effects: each `cl::opt` registers itself with LLVM command-line parsing. Pipeline builders later read these globals to decide whether to add passes or how to configure them.

## Dependencies

The file depends on `flang/Optimizer/Passes/CommandLineOpts.h` and LLVM command-line support. It uses LLVM codegen option enums for optimization and debug-info defaults.

## Integration Points

`Pipelines.cpp` consumes these options when constructing Flang optimization and codegen pipelines. Test tools can set the hidden flags to isolate pass behavior, reproduce failures, or compare old and new alias tagging.

## Risks

Because options are global, their defaults affect every pipeline created in a process. Hidden debug flags can mask failures if used accidentally. Option names are user-facing for tests, so renaming them can break test invocations and downstream workflows. Interactions such as `disableFirAliasTags` plus `useOldAliasTags` must remain consistent with FIR-to-LLVM TBAA options.

## Test and Build Signals

Build signals include successful linkage of all declared globals referenced by pipeline code. Test signals include command-line parsing for each hidden flag, pipeline changes when disable/enable flags are set, and correct propagation of allocation, TBAA, debug-info, external-name, and trampoline options.

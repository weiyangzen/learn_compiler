# Research: sources/llvm-project/flang/include/flang/Optimizer/Passes/CommandLineOpts.h

## Purpose
`CommandLineOpts.h` declares shared command-line options used by Flang optimizer and codegen tools, mostly for debugging and configuring pass pipelines.

## Important APIs/data structures
The file declares extern `llvm::cl::opt` variables for allocation behavior, runtime type descriptor handling, RTTI definition policy, optimizer pass disabling/enabling, codegen pass disabling/enabling, external name conversion, constant argument globalization, and compiler-generated name conversion. It also declares `defaultOptLevel` and `noDebugInfo`.

## Control flow
There is no control flow in the header. Definitions elsewhere bind these extern declarations to command-line options. Pipeline builders read the options and conditionally add or skip passes.

## Dependencies
It depends on LLVM debug options, optimization level, and command-line support.

## Integration points
`Pipelines.h` includes this header and uses options such as `disableCfgConversion`, `disableFirAvc`, `disableCodeGenRewrite`, and related flags when assembling pass pipelines.

## Risks
Global command-line options can couple test tools and production pipeline behavior. Debug options like ignoring missing type descriptors or changing RTTI linkage can produce IR that links or runs differently from normal compiler output.

## Test/build signals
Build coverage confirms extern declarations match definitions. Tool tests should check option parsing and pass-pipeline effects for major enable/disable flags.

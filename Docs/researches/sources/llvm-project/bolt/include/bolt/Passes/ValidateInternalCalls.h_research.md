# Research: sources/llvm-project/bolt/include/bolt/Passes/ValidateInternalCalls.h

## Purpose
Declares a validation and CFG repair pass for calls that target blocks inside the same function. It freezes unsupported internal-call patterns by marking functions non-simple so later BOLT optimizations do not mis-handle them.

## Important APIs/Data Structures
`ValidateInternalCalls` derives from `BinaryFunctionPass`. Helpers distinguish PIC trick calls from real internal calls, detect dangerous tail calls in PIC ranges, analyze safety, and clear `ProcessedInternalCall` annotations.

## Control Flow
`runOnFunctions()` visits functions with internal calls, fixes PIC-style internal calls as unconditional jumps when safe, attempts CFG repair for real internal calls, analyzes whether PIC computations remain safe under layout changes, and clears temporary annotations.

## Dependencies
Depends on `BinaryPasses.h`, CFG/call target information, branch fixing semantics, tail-call recognition, and MC annotations through `MCPlusBuilder`.

## Integration Points
Runs as post-processing before optimizations such as code reordering. It protects the rest of the pipeline, which assumes canonical CFGs without internal calls.

## Risks
The header explains why these cases are unsafe for general optimization: PIC offset computations can break after movement, and real internal calls imply a CFG format BOLT does not broadly support. Tail calls in PIC ranges are especially dangerous because instruction sizes can change.

## Test/Build Signals
Signals include functions with unsupported internal calls becoming non-simple, PIC calls converted to jumps only when safe, and no later `fixBranches` failures on validated functions.

# Research: sources/llvm-project/lld/MachO/LinkerOptimizationHints.h

## Purpose
`LinkerOptimizationHints.h` declares the Mach-O interface for applying linker optimization hints to an output buffer. It exposes a single function used by the writer after object sections have been laid out and copied.

## Important APIs/Data Structures
The only public API is `void applyOptimizationHints(uint8_t *outBuf, const ObjFile &obj)`. `ObjFile` is brought in through `InputFiles.h`, giving the implementation access to optimization-hint load-command data and object section/subsection mappings.

## Control Flow
The header does not define control flow. Its contract implies that callers provide the full output buffer and a parsed object file whose sections have final output offsets. The implementation then decides whether the object has hint data and patches eligible instructions in place.

## Dependencies
It depends on `InputFiles.h` for the `ObjFile` declaration and Mach-O input model. This is a narrow integration header between the writer and the LOH implementation.

## Integration Points
The writer or finalization phase includes this header to invoke ARM64 LOH optimization. It bridges input-file metadata (`LC_LINKER_OPTIMIZATION_HINT`) with final output bytes and target-specific instruction relaxation.

## Risks
The function mutates `outBuf`, so callers must ensure the buffer contains the referenced object's emitted section bytes and that layout is final. The header does not encode the architecture restriction; misuse on non-ARM64 objects must be prevented by call-site or implementation behavior.

## Test/Build Signals
Build coverage should catch signature changes. Behavioral tests live in the LOH implementation area and should verify output instruction bytes. No build or tests were run for this research report.

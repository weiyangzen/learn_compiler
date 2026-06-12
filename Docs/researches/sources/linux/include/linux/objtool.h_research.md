# Research: sources/linux/include/linux/objtool.h

## Purpose
Provides C and assembly annotations consumed by objtool for stack validation, unwind metadata, reachability markers, and selected no-instrumentation validation.

## Important APIs/data structures
Key macros include `UNWIND_HINT`, `STACK_FRAME_NON_STANDARD`, `STACK_FRAME_NON_STANDARD_FP`, `ASM_REACHABLE`, and `VALIDATE_UNRET_BEGIN`. Under `CONFIG_OBJTOOL`, they emit entries into `.discard.*` sections; otherwise they compile to empty annotations.

## Control flow
Annotated C or assembly emits metadata next to unusual control-flow or stack behavior. Objtool reads the discard sections during build analysis, validates stack/unwind state, and generates or checks ORC/frame-pointer metadata.

## Dependencies
Depends on `objtool_types.h`, `annotate.h`, assembler section syntax, `CONFIG_OBJTOOL`, `CONFIG_FRAME_POINTER`, and mitigation/noinstr configuration.

## Integration points
Integrates architecture entry code, low-level assembly, noinstr validation, and unwinder metadata generation with the kernel build pipeline.

## Risks
Incorrect hints can silence real unwind bugs or cause false objtool warnings. Non-standard frame annotations should remain exceptional because they reduce stack-trace validation coverage.

## Test/build signals
Build signals are objtool warnings or clean validation. Runtime signals are reliable stack traces and unwinding through annotated low-level paths.

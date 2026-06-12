# Research: sources/linux/tools/include/linux/objtool_types.h

## Purpose
Defines objtool unwind hint and annotation type constants shared with assembly and inline assembly code.

## Important APIs/data structures
`struct unwind_hint`, `UNWIND_HINT_TYPE_*` constants, instruction annotation `ANNOTYPE_*`, and `ANNOTYPE_DATA_SPECIAL`.

## Control flow
No runtime behavior; C builds get the structure definition while assembly can use the numeric constants.

## Dependencies
Includes `linux/types.h` outside assembly context.

## Integration points
Used by objtool-aware code to annotate stack unwinding, CFI-sensitive regions, retpoline safety, and special data.

## Risks
Constants must stay synchronized with objtool consumers. Incorrect hints can produce bad unwind metadata even if code compiles.

## Test/build signals
Build objtool annotation users and validate generated ORC/unwind metadata where applicable.

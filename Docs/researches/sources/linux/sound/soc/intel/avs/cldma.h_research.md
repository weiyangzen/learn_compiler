# Research: sources/linux/sound/soc/intel/avs/cldma.h

## Purpose
Declares the CLDMA code-loader interface used by AVS firmware loading code.

## Important APIs/data structures
Exposes `AVS_CL_DEFAULT_BUFFER_SIZE`, opaque `struct hda_cldma`, global `code_loader`, and function prototypes for setup, transfer, interrupt, lifecycle, and runtime data assignment.

## Control flow
The header has no runtime flow; it defines the contract consumed by `loader.c` and implemented by `cldma.c`.

## Dependencies
Depends on Linux size macros and HD-audio type declarations supplied through including C files.

## Integration points
Allows firmware loading code to treat CLDMA as an opaque loader without depending on register-layout internals. The global `code_loader` ties the implementation to one active code-loader stream.

## Risks
Because the struct is opaque, users must not stack-allocate or inspect CLDMA state outside `cldma.c`. The global object limits scalability to one loader instance.

## Test/build signals
Build signals are prototype agreement between `cldma.c` and users. Runtime validation belongs to CLDMA firmware loading paths in `loader.c`.

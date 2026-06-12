# Research: sources/linux/include/linux/auxvec.h

## Purpose

`auxvec.h` provides kernel access to auxiliary vector constants and defines the base size of the ELF auxiliary vector table used during process startup.

## Important APIs and Data Structures

The file includes `<uapi/linux/auxvec.h>` and defines `AT_VECTOR_SIZE_BASE` as `24`, described as the number of `NEW_AUX_ENT` entries in the auxiliary table excluding `AT_NULL`, `AT_IGNORE`, and `AT_NOTELF`.

## Control Flow

There is no runtime control flow in this header. It supplies preprocessor definitions used by code that constructs or sizes auxiliary vector entries.

## Dependencies

The only direct dependency is `<uapi/linux/auxvec.h>`, which defines the user-visible `AT_*` constants. Kernel ELF loader code depends on this header to agree with UAPI auxiliary vector numbering and sizing.

## Integration Points

This header integrates with exec and ELF binary loading paths that build the auxiliary vector passed to new user processes. The base size contributes to stack allocation and layout decisions for auxv entries.

## Risks

The main risk is size drift. If UAPI `AT_*` definitions change but `AT_VECTOR_SIZE_BASE` is not updated consistently, auxv sizing can be wrong. That may waste stack space at best or omit required entries at worst.

## Test and Build Signals

Build signals include successful compilation of binary format loaders that include aux vector definitions. Runtime signals include correct auxv contents visible to user space through process startup and `/proc` interfaces. No build or test was run for this report.

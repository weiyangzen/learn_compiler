# Research: sources/linux/arch/sparc/include/uapi/asm/param.h

## Purpose
Overrides the SPARC executable page size and then defers to generic parameter definitions.

## Important APIs/Data Structures
- `EXEC_PAGESIZE` is fixed at 8192 before including `<asm-generic/param.h>`.

## Control Flow
Preprocessor-only constant selection.

## Dependencies
Depends on `<asm-generic/param.h>`.

## Integration Points
Used by userspace and kernel ABI consumers that need the architecture’s executable page-size convention.

## Risks
Low complexity but ABI-visible: changing `EXEC_PAGESIZE` would affect loaders and compatibility expectations.

## Test/Build Signals
Build signal is correct preprocessing of page-size-sensitive headers.

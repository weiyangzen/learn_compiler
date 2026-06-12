# Research: sources/linux/arch/x86/include/uapi/asm/a.out.h

## Purpose
Preserves the legacy x86 a.out executable header ABI for userspace tooling that still references `struct exec` and size macros.

## Important APIs/Data Structures
`struct exec` plus macros `N_TRSIZE`, `N_DRSIZE`, and `N_SYMSIZE` are the exposed interface.

## Control Flow
The header is declarative. Consumers interpret the `exec` structure fields and use the macros to compute relocation and symbol-table sizes for legacy binary formats.

## Dependencies
Standalone UAPI compatibility header with no external includes in this file. Its meaning is inherited from historical a.out tooling.

## Integration Points
Primarily integrates with old binutils, loaders, or compatibility code paths that need x86-specific a.out field layout.

## Risks
Low kernel-runtime risk because modern systems rarely depend on a.out. The main risk is ABI breakage for legacy tooling if the structure or macros drift.

## Test/Build Signals
Build signal is header export compatibility. Test signal would come from userspace parsers or loaders of a.out binaries continuing to compile and interpret metadata correctly.

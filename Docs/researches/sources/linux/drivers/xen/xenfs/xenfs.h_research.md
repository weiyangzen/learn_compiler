# Research: sources/linux/drivers/xen/xenfs/xenfs.h

## Purpose
Provides local xenfs declarations shared between the xenfs source files.

## Important APIs/data structures
Declares `xsd_kva_file_ops`, `xsd_port_file_ops`, and `xensyms_ops` as external `struct file_operations` objects.

## Control flow
There is no runtime control flow. The header supplies compile-time linkage between `super.c` and the optional file operation providers.

## Dependencies
Depends on the Linux VFS `struct file_operations` type being visible to includers.

## Integration points
`super.c` uses these declarations to populate xenfs tree entries; `xenstored.c` and `xensyms.c` provide the definitions when their Kbuild configs include them.

## Risks
Because the declarations are unconditional, build configuration must ensure referenced definitions are present whenever `super.c` includes entries that use them. Header guard naming also matters because it is the only local xenfs interface.

## Test/build signals
Compile/link success under xenfs config combinations is the primary signal.

# Research: sources/linux/arch/s390/hypfs/hypfs_vm.h

## Purpose
Defines the wire-format structures and shared entry points used by the z/VM DIAG 0x2fc producers and filesystem projection code. The header is the contract between the raw diagnose collector and the text-oriented hypfs tree builder.

## Important APIs/Data Structures
- `struct diag2fc_data`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct diag2fc_parm_list`: named data layout or tagged type defined here and consumed by other s390 code.
- `diag2fc_free()`: visible helper or internal step that shapes how callers use this file.
- `_S390_HYPFS_VM_H_`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `DIAG2FC_NAME_LEN`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_S390_HYPFS_VM_H_`, `DIAG2FC_NAME_LEN`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.

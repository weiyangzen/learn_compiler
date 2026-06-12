# Research: sources/linux/arch/sparc/include/uapi/asm/Kbuild

## Purpose
Lists generated UAPI syscall-header outputs for SPARC.

## Important APIs/Data Structures
- `generated-y += unistd_32.h` and `generated-y += unistd_64.h` instruct the header-export/build machinery to produce the architecture-specific syscall-number headers.

## Control Flow
During header generation, Kbuild consumes these `generated-y` declarations and emits the generated `unistd_32.h` and `unistd_64.h` files into the exported UAPI tree.

## Dependencies
Depends on Kbuild’s generated-header infrastructure rather than C code.

## Integration Points
Feeds the exported userspace ABI for SPARC syscall numbering and is referenced indirectly by the arch header build rules.

## Risks
If these entries drift from the actual syscall table generation flow, user-visible syscall headers become incomplete or stale.

## Test/Build Signals
Primary build signal is successful generation of `unistd_32.h` and `unistd_64.h` during `headers_install` or normal arch header generation.

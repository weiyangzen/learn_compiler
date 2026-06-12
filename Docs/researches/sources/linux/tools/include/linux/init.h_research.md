# Research: sources/linux/tools/include/linux/init.h

## Purpose
Defines kernel init/exit section annotations and setup parameter records for tools builds.

## Important APIs/data structures
`__init`, `__exit`, `__section`, `__initconst`, `__meminit`, `__setup_param`, `__setup`, `early_param`, and `struct obs_kernel_param`.

## Control flow
Setup macros emit a static string and a static `obs_kernel_param` object in `.init.setup` with function pointer and early flag.

## Dependencies
Includes `linux/compiler.h` for `__used` and alignment attributes.

## Integration points
Allows kernel-derived option parsing declarations to compile and retain section-shaped metadata where needed.

## Risks
The userspace tools environment may not process `.init.setup` sections unless a consumer explicitly scans them. Many annotations are no-ops.

## Test/build signals
Object inspection can verify section emission for `__setup`; compile-only coverage validates annotations.

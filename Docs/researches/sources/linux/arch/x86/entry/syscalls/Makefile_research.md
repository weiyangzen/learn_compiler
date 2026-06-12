# Research: sources/linux/arch/x86/entry/syscalls/Makefile

## Purpose
Generates the x86 syscall-number UAPI headers, internal syscall dispatch headers, and Xen hypercall header from the architecture’s syscall tables.

## Important APIs/Data Structures
The important targets are generated files such as `unistd_32.h`, `unistd_64.h`, `unistd_x32.h`, `unistd_32_ia32.h`, `unistd_64_x32.h`, `syscalls_32.h`, `syscalls_64.h`, `syscalls_x32.h`, and `xen-hypercalls.h`. It uses helper scripts `scripts/syscallhdr.sh`, `scripts/syscalltbl.sh`, and `scripts/xen-hypercalls.sh`, with ABI selectors like `i386`, `common,64`, `common,x32`, and prefixes like `ia32_` or `x32_`.

## Control Flow
Make evaluates the syscall table sources, defines per-target variables such as `abis`, `offset`, and `prefix`, then invokes `if_changed` rules to regenerate headers. UAPI number headers and internal dispatch headers are emitted separately, after which the generated outputs are added to `targets` so the build tracks them properly.

## Dependencies
Depends on `syscall_32.tbl`, `syscall_64.tbl`, Kbuild infrastructure, and the shell helper scripts in the top-level `scripts/` tree. The generated outputs are consumed directly by `syscall_32.c`, `syscall_64.c`, and many other architecture and syscall definitions.

## Integration Points
This file is the build-time glue between human-edited syscall table files and C sources that include generated `asm/syscalls_*.h` and `asm/unistd_*.h`. It also conditionally integrates Xen hypercall metadata when `CONFIG_XEN` is enabled.

## Risks
The biggest risk is silent ABI drift if table, ABI selector, or prefix settings are wrong. A bad generated header can misnumber syscalls, break x32 offsets, or mismatch prototypes across multiple compile units.

## Test/Build Signals
Primary signals are regenerated headers under `arch/$(SRCARCH)/include/generated/{asm,uapi/asm}` and successful recompilation of syscall dispatch code. Any mismatch usually surfaces quickly as compile errors, missing symbols, or syscall-number regressions in runtime tests.

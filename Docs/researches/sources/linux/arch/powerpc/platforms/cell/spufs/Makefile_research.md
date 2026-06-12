# Research: sources/linux/arch/powerpc/platforms/cell/spufs/Makefile

## Purpose
- Defines how the `spufs` filesystem and its SPU-side context-switch payloads are built.
- Connects normal kernel objects with a special SPU cross-toolchain flow that generates save/restore blobs for `switch.o`.

## Important APIs/Data Structures
- `obj-$(CONFIG_SPU_FS) += spufs.o`: top-level gate for the filesystem object.
- `spufs-y` and `spufs-$(CONFIG_COREDUMP)`: object lists composing `spufs.o`.
- SPU toolchain variables: `SPU_CC`, `SPU_AS`, `SPU_LD`, `SPU_OBJCOPY`, and corresponding flags.
- Generated artifacts: `spu_save_dump.h`, `spu_restore_dump.h`, and `switch.o`.

## Control Flow
- Normal C objects (`inode.o`, `file.o`, `context.o`, `sched.o`, `backing_ops.o`, `hw_ops.o`, `run.o`, `gang.o`, `fault.o`, `lscsa_alloc.o`, and optional `coredump.o`) are linked into `spufs.o`.
- `switch.o` depends on generated dump headers, which come from SPU-side source files compiled/assembled with the SPU cross toolchain, linked into SPU executables, converted to raw binaries, then hexdumped into C headers.
- `sched.o` gets extra include flags so trace-event generated headers resolve correctly.

## Dependencies
- Requires a working SPU cross toolchain prefixed with `spu-`.
- Assumes `hexdump` is present during build to materialize the generated C arrays.
- Implicitly depends on `spu_save.c`, `spu_restore.c`, `spu_save_crt0.S`, and `spu_restore_crt0.S` even though they are not linked as normal kernel objects.

## Integration Points
- Generated dump headers feed `switch.o`, which is the context-switch core referenced by declarations in `spufs.h`.
- The object list shows which C files in this subset are actually part of the filesystem object and which are support assets.

## Risks
- Build breaks are easy if the SPU toolchain is missing or mismatched; this Makefile has a nonstandard multi-stage artifact pipeline.
- The `objcopy` rule references `$(src)/spu_%` as the binary input path, which depends on the kernel build system’s generated-source conventions.
- Generated headers are auto-created and listed in `clean-files`; stale artifacts can confuse debugging if the pipeline is bypassed.

## Test/Build Signals
- `CONFIG_SPU_FS` controls whether `spufs.o` exists at all.
- `CONFIG_COREDUMP` toggles `coredump.o`.
- Successful build of `switch.o` is the strongest signal that the SPU save/restore microprogram pipeline is intact.

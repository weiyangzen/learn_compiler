# Research: sources/libunwind/src/coredump/_UCD_access_reg_linux.c

## Purpose
Implements the Linux-side coredump register accessor, including several architecture-specific register remapping schemes from libunwind numbering to kernel/core-note layouts.

## Important APIs/Data Structures
Exports `_UCD_access_reg()`. The core data source is `ui->prstatus->pr_reg`, which may be a flat `long[]` image or an architecture-specific struct image. Local `remap_regs[]` tables adapt libunwind register IDs for MIPS, s390x, x86, x86_64, LoongArch64, and others.

## Control Flow
The function rejects writes, validates `regnum`, applies special-case normalization such as mapping RISC-V `PC` to slot 0, and then either indexes directly into `pr_reg` or first remaps through a static table. On success it logs and returns the selected register value; invalid inputs go through a shared `badreg` path.

## Dependencies
Depends on `_UCD_internal.h`, libc `offsetof`, and target-specific kernel register layout headers such as `<asm/reg.h>` or `<asm/ptrace.h>` selected by preprocessor branches.

## Integration Points
Serves as `.access_reg` in `_UCD_accessors`, so it feeds every remote cursor created over a Linux core file and underpins DWARF register recovery.

## Risks
The file is preprocessor-heavy and easy to desynchronize from kernel ABI changes. Some branches assume `pr_reg` is a raw struct image, which is fragile if note formats vary across kernels or ABIs.

## Test/Build Signals
Build success on each target architecture is essential because unsupported branches end in `#error`. Useful runtime tests include unwinding Linux cores across multiple architectures and validating GP/SP/IP recovery.

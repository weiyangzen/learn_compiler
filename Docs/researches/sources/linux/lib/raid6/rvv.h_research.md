# Research: sources/linux/lib/raid6/rvv.h

## Purpose
This header provides the shared RISC-V Vector glue for RAID6 vector backends. It abstracts kernel versus userspace vector context handling and defines the wrapper macro that turns low-level RVV assembly routines into RAID6 algorithm descriptors.

## Important APIs/Data Structures
`rvv_has_vector()` is the capability predicate used by RAID6 algorithm selection. `RAID6_RVV_WRAPPER(_n)` emits wrapper functions around `raid6_rvvN_gen_syndrome_real()` and `raid6_rvvN_xor_syndrome_real()` and declares `struct raid6_calls const raid6_rvvxN`. The generated descriptor advertises `gen_syndrome`, `xor_syndrome`, validity, name, and cache-hint status.

## Control Flow
In kernel builds, the header includes `<asm/vector.h>` and uses `kernel_vector_begin()` and `kernel_vector_end()`. In userspace test builds, those become no-ops, and `has_vector()` is implemented with `getauxval(AT_HWCAP) & COMPAT_HWCAP_ISA_V`. The macro-generated wrappers bracket each real vector routine with vector-context begin/end calls, then forward `disks`, `bytes`, `start`, `stop`, and `ptrs`.

## Dependencies
The header depends on `<linux/raid/pq.h>` for `struct raid6_calls`, on architecture vector support in kernel builds, and on `<sys/auxv.h>` plus `<asm/hwcap.h>` in userspace builds.

## Integration Points
`rvv.c` consumes this header to register `rvvx1`, `rvvx2`, `rvvx4`, and `rvvx8`. The RAID6 test Makefile also relies on the userspace branch so the same source can be compiled outside the kernel tree.

## Risks
The userspace `has_vector()` branch assumes RISC-V HWCAP definitions are available and compatible with the build host headers. The macro declares the real functions inside wrapper bodies, so signature drift in `rvv.c` will surface as compile-time errors but can be hard to diagnose. Incorrect vector begin/end handling would risk leaking vector state in kernel context.

## Test/Build Signals
Successful RISC-V RAID6 test builds indicate that userspace HWCAP headers and the wrapper macro signatures match the real implementation. Runtime algorithm selection should skip these backends when the vector HWCAP is absent.


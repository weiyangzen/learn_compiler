# Research: sources/linux/lib/raid6/test/Makefile

## Purpose
This Makefile builds a userspace RAID6 algorithm test library and executable from selected kernel RAID6 sources. It adapts object lists and compiler flags to the host architecture so architecture-specific SIMD implementations can be validated outside a full kernel build.

## Important APIs/Data Structures
The central targets are `raid6.a` and `raid6test`. `OBJS` starts with integer, recovery, algorithm, and table objects, then conditionally adds x86, ARM NEON, PowerPC/Altivec, LoongArch SIMD, or RISC-V RVV objects. Pattern rules copy `.c` and `.uc` files from the parent RAID6 directory and use `unroll.awk` to generate unrolled sources.

## Control Flow
The Makefile detects `ARCH` through `uname -m`, sets architecture-specific `CFLAGS`, derives feature flags such as `IS_X86`, `HAS_NEON`, `HAS_ALTIVEC`, and `HAS_RVV`, and appends object files accordingly. It builds generated integer and SIMD sources from `.uc` templates, generates `tables.c` from `mktables`, archives objects into `raid6.a`, and links `test.c` with that archive.

## Dependencies
The build depends on `gcc`, `ld`, `awk`, `ar`, `ranlib`, kernel RAID6 sources in the parent directory, and selected architecture include directories under `../../../arch`. It probes some assembler support by compiling snippets, especially for Altivec and LoongArch LSX/LASX.

## Integration Points
This is the build entry point for `sources/linux/lib/raid6/test/test.c`. It also validates that architecture backends can compile in userspace through compatibility headers such as `x86.h` and `rvv.h`.

## Risks
The Makefile copies generated and source files into the test directory, so stale generated files can confuse manual debugging if `clean` is not run. Host architecture detection controls coverage; cross-architecture backends are not tested unless the Makefile is adapted. Toolchain feature probes rely on the default `gcc`, not necessarily the compiler used for the kernel.

## Test/Build Signals
`make -C sources/linux/lib/raid6/test` should produce `raid6test` for the host. `make clean` removes generated `.c`, `.uc`, object, archive, table, and executable files. A successful `raid6test` run is the primary functional signal.


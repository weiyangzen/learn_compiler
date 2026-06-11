# Research: sources/llvm-project/clang/test/Driver/mips-fsf.cpp

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-fsf.cpp`
- Purpose: exhaustive Clang driver regression matrix for the FSF-style MIPS GCC toolchain layout, checking both frontend include discovery and linker/sysroot selection under `-###`.
- Important symbols/configuration: `RUN:` lines invoke `--target=...`, `--gcc-toolchain=%S/Inputs/mips_fsf_tree`, `-stdlib=libstdc++`, and many MIPS mode switches; `FileCheck` prefixes encode endianness (`BE`/`EL`), float mode (`HF`/`SF`), ISA/ABI (`32`, `32R2`, `64`, `N32`, `64`), code mode (`mips16`, `micromips`), libc (`uclibc`), and NaN mode (`nan2008`).
- Dependencies: relies on `FileCheck`, Clang’s driver `-###` output stability, and the synthetic GCC/sysroot tree under `Inputs/mips_fsf_tree`; `[[TC]]` captures the discovered GCC libdir and is reused across include/lib/sysroot expectations.
- Integration role: validates the naming conventions Clang uses to map MIPS option combinations onto libstdc++ include suffixes, crt object directories, library search paths, sysroot subdirectories, and dynamic linker names.
- Risks: extremely large duplicated matrix is brittle to intentional output reshaping; failures may be noisy and hard to localize; defaults are encoded directly, including alias expectations that `mips32r3/r5` behave like `mips32r2` and `mips64r3/r5` like `mips64r2`.
- Study notes: the core pattern is “option tuple -> directory suffix”; notable suffix fragments include `/sof`, `/nan2008`, `/mips16`, `/micromips`, `/el`, `/uclibc`, `/64`, and `/mips64`, with linker name changes for `nan2008` and uClibc variants.

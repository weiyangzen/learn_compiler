# Research: sources/llvm-project/clang/test/Driver/mips-mti-linux.c

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-mti-linux.c`
- Purpose: validates driver/linker invocation for the GPL-free MIPS MTI Linux toolchain, using musl-style sysroots.
- Important symbols/configuration: `-no-canonical-prefixes`, `-rtlib=platform`, `-fuse-ld=ld`, and explicit `--sysroot`; big- and little-endian `mips32r2` hard-float cases check `ld.lld`, musl dynamic linker names, sysroot crt objects, and `libclang_rt.builtins-mips.a`.
- Dependencies: synthetic sysroot under `Inputs/mips_mti_linux/sysroot`; this test deliberately uses Clang’s runtime library path instead of GCC multilib probing.
- Integration role: ensures the non-GCC-style MTI Linux target picks the expected triple, sysroot subdirectory, musl loader, and compiler-rt builtins library.
- Risks: the file’s FIXME states `--sysroot` is not truly supported for this toolchain/triple, so the test locks in a partially artificial path construction.
- Study notes: unlike the GCC-toolchain tests, this one is centered on Clang/LLD/runtime integration rather than libstdc++ include multilib discovery.

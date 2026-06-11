# Research: sources/llvm-project/clang/test/Driver/ps5-linker.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/ps5-linker.c`
- Purpose: exhaustive PS5 driver regression test for linker command construction under `--target=x86_64-sie-ps5`.
- Important configuration: checks target emulation (`-m elf_x86_64_fbsd`), default PIE, non-PIE `--image-base=0x400000`, PS5-specific `-z`/`--hash-style`/`--eh-frame-hdr` flags, `--build-id=uuid`, default linker scripts, JMC plugin/library flags, sysroot propagation, implicit `-L` ordering, and `--fat-lto-objects`.
- Dependencies: Clang `-###` driver output, `FileCheck`, environment variable `SCE_PROSPERO_SDK_DIR`, temporary directories for SDK layout simulation.
- Integration role: documents PS5 ABI/toolchain policy at the driver boundary, especially CRT/library selection and linker-script defaults for executable/shared/static/relocatable modes.
- Risks: very broad coverage means benign driver formatting/order changes can break many checks; note the visible typoed triples `x64_64-sie-ps5` in sysroot/library-path tests are part of the test text and worth checking against driver behavior if this starts failing.
- Study note: this file is effectively a spec for PS5 link-line policy, not a source program.

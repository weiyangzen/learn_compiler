# Research: sources/llvm-project/clang/test/Driver/avr-toolchain.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/avr-toolchain.c`
- Purpose: broad AVR toolchain discovery and warning-policy test.
- Key coverage: sysroot include discovery, default `-fno-use-init-array` / `-fno-use-cxa-atexit`, `-nostdinc`/`-nostdlibinc`, missing-`-mmcu` warnings, `-fuse-ld` validation, `ld.lld` vs `avr-ld`, `-T`, and `rtlib=libgcc` vs `compiler-rt`.
- Dependencies/integration: multiple synthetic sysroots/resource dirs under `Inputs`, plus `%clang -###` and `FileCheck`.
- Risks/study notes: warning text and path layout are pinned closely; this file is a high-value contract for AVR sysroot and runtime selection behavior.

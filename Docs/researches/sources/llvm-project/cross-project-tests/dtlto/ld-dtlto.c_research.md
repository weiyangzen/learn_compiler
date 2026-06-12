# Research: sources/llvm-project/cross-project-tests/dtlto/ld-dtlto.c

## Purpose

`ld-dtlto.c` verifies distributed ThinLTO through the ELF `ld.lld` path and checks that remote backend `--save-temps` artifacts are preserved with expected names.

## Important APIs/Data Structures

- The source defines `_start()` as a freestanding entry point.
- RUN lines drive `%clang --target=x86_64-linux-gnu -flto=thin -fuse-ld=lld`.
- `-fthinlto-distributor=%python` and `-Xthinlto-distributor=%llvm_src_root/utils/dtlto/local.py` select the distributor.
- FileCheck patterns describe the linked output and backend temporary files.

## Control Flow

The test creates an empty temporary directory, performs a ThinLTO link with remote compiler arguments requesting saved temps, lists the directory, and checks for `a.out` plus the expected `ld-dtlto-*.s.*.bc` pipeline artifacts.

## Dependencies

It requires `ld.lld`, clang, Python, the x86 registered target, and the LLVM DTLTO local distributor script. The test is intentionally freestanding via `-nostdlib`.

## Integration Points

The file exercises clang driver, lld ThinLTO distribution, remote backend invocation, and lit substitutions from the cross-project suite. It complements the Windows COFF DTLTO test in `link-dtlto.c`.

## Risks

The FileCheck list is sensitive to temp-file naming and ThinLTO pipeline stage changes. Missing distributor support or target registration will skip or fail the test before reaching the artifact checks.

## Test/Build Signals

Required signals are a successful ELF link and an exact sorted directory listing containing `a.out`, assembly, preopt/promote/internalize/import/opt/precodegen bitcode files, and a resolution file with no extras outside the expected list.

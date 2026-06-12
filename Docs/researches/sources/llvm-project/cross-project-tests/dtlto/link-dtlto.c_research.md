# Research: sources/llvm-project/cross-project-tests/dtlto/link-dtlto.c

## Purpose

`link-dtlto.c` verifies distributed ThinLTO through the Windows COFF `lld-link` path and checks `--save-temps` output from the remote backend.

## Important APIs/Data Structures

- `_start()` provides a minimal console entry point.
- `%clang --target=x86_64-pc-windows-msvc -c -flto=thin` creates `dtlto.obj`.
- `lld-link /subsystem:console /entry:_start` links the object.
- `-thinlto-distributor`, `-thinlto-distributor-arg`, `-thinlto-remote-compiler`, and `-thinlto-remote-compiler-arg:--save-temps` configure DTLTO.

## Control Flow

The test creates a temp directory, compiles bitcode into a COFF object, links it through `lld-link` with the local DTLTO distributor, lists outputs, and validates the executable, object, assembly, bitcode stage temps, and resolution file.

## Dependencies

It requires `lld-link`, clang, Python, and an x86 target configuration. The local directory config further marks DTLTO tests unsupported without clang and `x86-registered-target`.

## Integration Points

This is the COFF counterpart to `ld-dtlto.c`, covering the lld-link option spelling and remote compiler path. It also depends on lit substitutions for `%llvm_src_root` and `%python`.

## Risks

Expected output is coupled to lld-link temp naming and ThinLTO stage order. Host path quoting and Windows tool availability can be fragile in cross-platform lit runs.

## Test/Build Signals

A passing run produces exactly `dtlto.exe`, `dtlto.obj`, `dtlto.s`, five numbered backend bitcode files, and `dtlto.s.resolution.txt` in sorted order.

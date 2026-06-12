# Research: sources/llvm-project/lld/test/ELF/compress-sections-err.s

## Purpose
Checks diagnostics when lld is built without zlib but compression options request zlib.

## Important APIs/Data Structures
Uses `--compress-debug-sections=zlib`, `--compress-debug-sections=none`, and `--compress-sections=foo=zlib` around a minimal `_start` object.

## Control Flow
Under `UNSUPPORTED: zlib`, the test confirms that a later `none` cancels an earlier zlib request without output, while active zlib requests fail with specific diagnostics.

## Dependencies
Requires x86 and intentionally excludes zlib-enabled configurations; uses `llvm-mc`, `ld.lld`, `count`, and `FileCheck`.

## Integration Points
Targets lld's feature gating and option override behavior for compression backends.

## Risks
The linker may incorrectly try to use unavailable zlib, fail even when disabled by a later option, or issue noisy duplicate errors.

## Test/Build Signals
The canceled compression command emits zero lines; active debug or generic section zlib compression emits the checked `LLVM_ENABLE_ZLIB` error.

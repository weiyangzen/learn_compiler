# Research: sources/llvm-project/lld/test/COFF/Inputs/msvclto.s

## Purpose
Tiny assembly object defining `foo` for MSVC LTO interaction tests. It supplies a native object definition alongside LTO modules.

## Important APIs/Data Structures
Global `foo` label with `ret`.

## Control Flow
The native object is read by lld before or alongside LTO-generated objects. It can satisfy references or create duplicate-definition scenarios with bitcode modules.

## Dependencies
Depends on COFF assembly and lld's mixed native/LTO symbol resolution.

## Integration Points
Used in MSVC LTO tests as a non-bitcode counterpart to `msvclto-order-a.ll` and `msvclto-order-b.ll`.

## Risks
The symbol name intentionally overlaps other fixtures. Renaming it removes mixed native/LTO conflict coverage.

## Test/Build Signals
Expected output is either successful resolution to the native `foo` or a deterministic duplicate/ordering diagnostic, as asserted by the parent test.


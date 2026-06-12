# Research: sources/llvm-project/lld/test/ELF/debug-dead-reloc-tls.s

## Purpose
x86-64 check that debug relocations referencing discarded TLS local and global symbols produce the expected tombstone values.

## Important APIs/Data Structures
Uses `.tbss`, local/global TLS labels, `@dtpoff` relocations with large addends, and a 32-bit `@dtpoff` form followed by sentinel `-1`.

## Control Flow
With `--gc-sections`, the TLS storage is discarded. `llvm-objdump -s` verifies that 64-bit TLS references become zero and the 32-bit form becomes `ffffffff` as checked.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`.

## Integration Points
Covers x86 TLS relocation treatment in non-alloc debug data after GC.

## Risks
Incorrectly preserving addends like `0x8000` can produce misleading debug TLS locations for discarded storage.

## Test/Build Signals
`.debug_info` contains two zero qwords followed by a zero long and `ffffffff`.

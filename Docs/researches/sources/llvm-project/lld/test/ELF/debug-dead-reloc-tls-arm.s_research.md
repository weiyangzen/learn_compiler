# Research: sources/llvm-project/lld/test/ELF/debug-dead-reloc-tls-arm.s

## Purpose
ARM-specific check that debug relocations referencing discarded TLS symbols resolve to a tombstone rather than causing TLS relocation failures.
The scenario is intentionally small so it isolates the ARM relocation kind from the larger cross-architecture dead-debug relocation tests.

## Important APIs/Data Structures
Uses ARM `R_ARM_TLS_LDO32` syntax `tls(tlsldo)`, `.tbss` TLS storage, and `.debug_info` non-alloc data.
The live root is `_start`, while the TLS definition is placed in a writable TLS NOBITS section that is not referenced by alloc code.

## Control Flow
The object is linked with `--gc-sections`; the TLS symbol is discarded and `llvm-objdump -s` verifies `.debug_info` contains zero.
Because `.debug_info` is non-alloc, the relocation is not treated as a reason to keep the TLS section alive.

## Dependencies
Requires ARM support, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`.

## Integration Points
Covers architecture-specific TLS relocation handling in lld's dead debug relocation path.
It complements the x86-64 TLS test by proving the tombstone path recognizes ARM's assembler syntax and relocation encoding.

## Risks
Generic tombstone logic may miss ARM TLS relocation types or incorrectly apply dynamic TLS semantics to debug data.
Either mistake can make debug-only TLS references fatal during GC even though the final program has no runtime dependency on the TLS object.

## Test/Build Signals
The `.debug_info` section dump is four zero bytes.
The absence of extra diagnostics is also a signal: the ARM TLS relocation is consumed as dead debug data, not rejected as an unsupported dynamic TLS relocation.

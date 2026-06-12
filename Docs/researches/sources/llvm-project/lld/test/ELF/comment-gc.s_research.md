# Research: sources/llvm-project/lld/test/ELF/comment-gc.s

## Purpose
Ensures `.comment` merge-string contents from multiple objects survive `--gc-sections` during a shared link.

## Important APIs/Data Structures
Uses assembler `.ident "foo"`, an `_start` symbol, and ELF `.comment` merge-string output containing producer strings including the linker marker.

## Control Flow
This object and `Inputs/comment-gc.s` are assembled and linked with `--gc-sections -shared`. `llvm-objdump -s` checks the final `.comment` payload ordering and retention.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`; companion input is `Inputs/comment-gc.s`.

## Integration Points
Exercises non-alloc metadata retention in the GC pass and `.comment` string merging with lld's own identification string.

## Risks
A GC implementation that treats `.comment` like ordinary unreachable non-alloc data could drop producer metadata or change merge order unexpectedly.

## Test/Build Signals
The output must contain `.comment` text equivalent to `foo`, `LLD 1.0`, and `bar`, with no section removal affecting this metadata.

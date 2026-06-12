# Research: sources/llvm-project/lld/test/ELF/copy-rel-large.s

## Purpose
Ensures lld can create a copy relocation for an object symbol whose size exceeds 32 bits.

## Important APIs/Data Structures
Builds a DSO defining `foo` with `.size foo, 0x100000001`, then references it from an executable via `.quad foo`.

## Control Flow
The inline DSO source is assembled and shared-linked, this file is assembled, and the executable link is inspected with `llvm-readelf -S --dyn-syms`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`.

## Integration Points
Covers copy relocation size accounting, `.bss.rel.ro` allocation, and 64-bit symbol-size propagation.

## Risks
Truncating `st_size` to 32 bits would under-allocate the copy relocation and publish the wrong ABI metadata.

## Test/Build Signals
The executable contains `.bss.rel.ro`, and dynamic symbol `foo` has size `4294967297`.

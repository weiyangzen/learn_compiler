# Research: sources/linux/arch/s390/include/asm/mem_encrypt.h

## Purpose
Declares the s390 arch hooks for toggling encrypted versus decrypted memory mappings.

## Important APIs/data structures
The entire interface is `set_memory_encrypted()` and `set_memory_decrypted()`.

## Control flow
No inline logic exists. Callers ask the architecture layer to change the encryption state of a virtual address range measured in pages.

## Dependencies
This header is intentionally minimal and assembly-excluded.

## Integration points
Used by generic memory-encryption aware code and any s390-specific facility that needs to transition memory between encrypted and unencrypted mappings.

## Risks
Because the file is only an interface, the main risk is semantic mismatch around whether the operation is purely page-table state, requires TLB synchronization, or depends on hardware mode. Callers must not assume x86-specific semantics.

## Test/build signals
Build-time linkage is the immediate signal. Runtime validation would require memory-encryption capable environments and exercising both transitions.

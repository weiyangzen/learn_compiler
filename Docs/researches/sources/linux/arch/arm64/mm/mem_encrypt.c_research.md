# Research: sources/linux/arch/arm64/mm/mem_encrypt.c

## Purpose
This file is a thin ARM64 dispatcher for page-level memory encryption and decryption. It does not implement any encryption scheme itself; instead it exposes the generic Linux `set_memory_encrypted()` and `set_memory_decrypted()` APIs and routes them to one architecture-specific backend registered at runtime.

## Important APIs/Data Structures
- `arm64_mem_crypt_ops_register()` installs a single `struct arm64_mem_crypt_ops`.
- `set_memory_encrypted()` and `set_memory_decrypted()` are exported GPL symbols used by kernel code needing page-state transitions.
- Static state is one global pointer `crypt_ops`.

## Control Flow
- A confidential-computing backend registers once through `arm64_mem_crypt_ops_register()`.
- Callers invoke `set_memory_encrypted()` or `set_memory_decrypted()`.
- If no backend exists, or if the address is not page-aligned, the function returns without performing work.
- Otherwise the request is forwarded to the registered backend `encrypt` or `decrypt` callback.

## Dependencies
- ARM64 backend contract from `<asm/mem_encrypt.h>`.
- Generic MM definitions for alignment and page granularity.
- The real implementation lives in another subsystem, for example the realm-specific hooks in `pageattr.c`.

## Integration Points
- Serves as the architecture-visible API layer for dynamic page sharing/protection changes.
- Backends such as realm support plug into it by supplying `struct arm64_mem_crypt_ops`.
- Exported symbols make it usable by loadable in-kernel subsystems that need memory state transitions.

## Risks
- Only one backend can register, so platform composition is intentionally restrictive.
- Returning success when no backend is registered avoids breaking generic callers, but it can hide misconfiguration on platforms that expected protection transitions.
- Alignment errors are only warned on; callers may not notice requests were effectively ignored.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL(set_memory_encrypted)` and `EXPORT_SYMBOL_GPL(set_memory_decrypted)` are the main linkage signals.
- Double registration is flagged with `WARN_ON`.
- Functional testing depends on a backend being registered; by itself this file has no standalone side effects.

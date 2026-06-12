# Research: sources/linux/include/linux/sprintf.h

## Purpose
This header declares kernel formatting helpers related to numeric conversion, pointer hashing, and Rust formatting integration.

## Important APIs/Data Structures
Important APIs are `num_to_str()`, `hash_pointers_finalize()`, and `rust_fmt_argument()`. The header also exposes the `no_hash_pointers` boolean and conditionally defines `PTR_IF()` to preserve pointer hashes or redact them under `CONFIG_PRINTK_INDEX`.

## Control Flow
There is no complex control flow in the header. It declares formatting helpers and selects the `PTR_IF()` macro expansion based on whether printk indexing needs pointer-index metadata.

## Dependencies
It depends on `stdarg.h`, `types.h`, `stddef.h`, and printk-index configuration.

## Integration Points
Kernel printk and string-formatting code use these declarations. Pointer hashing finalization interacts with boot-time security policy and SLUB debug state; Rust formatting paths use `rust_fmt_argument()`.

## Risks
Pointer formatting is security-sensitive because unhashed addresses can leak KASLR information. Format helper declarations also need to match implementation prototypes exactly for C and Rust integration.

## Test/Build Signals
Signals include format-string selftests, printk pointer hashing behavior with and without `no_hash_pointers`, `CONFIG_PRINTK_INDEX` builds, and Rust-enabled kernel builds that exercise `rust_fmt_argument()`.

# Research: sources/gcc/libsanitizer/include/system/linux/types.h

## Purpose
This wrapper works around an old naming conflict between Linux kernel types and `sys/ustat.h` by temporarily renaming `ustat` while including the native header.

## Important APIs/data structures
- It defines the include guard `LINUX_TYPES_WRAPPER_H`.
- It `#define`s `ustat` to `__asan_bad_ustat`, includes `#include_next <linux/types.h>`, then `#undef`s `ustat`.
- No functions or structs are introduced; the key exported behavior is macro hygiene around the system header include.

## Control flow
Control flow is purely preprocessor-based. The wrapper temporarily changes the token environment for the native include, then restores it.

## Dependencies
It depends on the platform `<linux/types.h>` and on the historical fact that some versions conflicted with `sys/ustat.h`.

## Integration points
The file integrates broadly because many Linux-kernel-facing headers include `linux/types.h`. Keeping this wrapper safe prevents otherwise unrelated sanitizer code from inheriting the old namespace collision.

## Risks
Macro-based renaming is fragile if the included header expands or uses `ustat` in unexpected ways. Still, the scope is tightly bounded by the immediate `undef`, which limits collateral damage.

## Test/build signals
The strongest signal is successful preprocessing and compilation in environments with the historical conflict. The wrapper’s narrow include-rename-restore pattern is a recognizable portability idiom.

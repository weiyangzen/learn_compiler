# Research: sources/linux/tools/include/linux/types.h

## Purpose

`types.h` defines the basic Linux tools type vocabulary. It bridges host standard integer types, exported asm types, GFP flags, endian-tagged integer aliases, atomic wrappers, address types, and list node declarations.

## Important APIs/Data Structures

The file defines `gfp_t`, `u64`, `s64`, `u32`, `s32`, `u16`, `s16`, `u8`, `s8`, `ullong`, `__le16`, `__be16`, `__le32`, `__be32`, `__le64`, `__be64`, `__sum16`, `__wsum`, `phys_addr_t`, `atomic_t`, `atomic_long_t`, `struct list_head`, `struct hlist_head`, and `struct hlist_node`. It also defines compatibility annotations such as `__bitwise`, `__force`, `__user`, `__must_check`, and `__cold`.

## Control Flow

There is no runtime flow. Preprocessor choices select sane userspace type behavior, checker annotations, physical address width, and aligned 64-bit aliases.

## Dependencies

The header includes `<stdbool.h>`, `<stddef.h>`, `<stdint.h>`, `<asm/types.h>`, and `<asm/posix_types.h>`. It depends on exported kernel UAPI asm headers for base `__u*` and `__s*` types.

## Integration Points

This is a foundational integration point for nearly all Linux tools headers. It lets code copied from the kernel use familiar type names while compiling as user-space C.

## Risks

Configuration-sensitive aliases such as `phys_addr_t` must match the data being parsed. Annotation macros are mostly erased outside sparse/checker builds, so they provide limited type safety in normal host compilation.

## Test/Build Signals

Signals include broad compile coverage on 32-bit and 64-bit hosts, sparse/checker builds when available, and static assertions for type sizes and alignment-sensitive aliases such as `__aligned_u64`.

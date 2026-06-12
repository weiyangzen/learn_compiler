# Research: sources/linux/include/linux/iova_bitmap.h

## Purpose
This header declares the IOVA dirty/range bitmap interface used by IOMMUFD-enabled code to track I/O virtual address ranges at a caller-supplied page granularity. It exposes only an opaque `struct iova_bitmap`, keeping the bitmap layout private to the implementation.

## Important APIs and Data Structures
The central callback type is `iova_bitmap_fn_t`, called with a bitmap, IOVA start, byte length, and opaque user pointer. Public operations are `iova_bitmap_alloc()`, `iova_bitmap_free()`, `iova_bitmap_for_each()`, and `iova_bitmap_set()`. When `CONFIG_IOMMUFD_DRIVER` is disabled, inline stubs return `NULL`, no-op, or `-EOPNOTSUPP`.

## Control Flow
Callers allocate a bitmap over an IOVA range with a user-space `u64 __user *data` backing pointer, set dirty/range spans with `iova_bitmap_set()`, then iterate ranges through `iova_bitmap_for_each()` and a callback. Cleanup is explicit through `iova_bitmap_free()`.

## Dependencies
The header depends on Linux scalar types, errno values, user-pointer annotations, and the `CONFIG_IOMMUFD_DRIVER` build option.

## Integration Points
It integrates with IOMMUFD driver paths that need a compact ABI-facing bitmap for IOVA ranges. The opaque type keeps users from depending on internal representation.

## Risks
Risk centers on feature-gated behavior: code must handle `NULL` allocation and `-EOPNOTSUPP` iteration when IOMMUFD support is absent. Range length and page-size alignment are also implementation-sensitive.

## Test/Build Signals
Builds should verify both enabled and disabled `CONFIG_IOMMUFD_DRIVER` configurations. Runtime tests should cover allocation failure, unsupported stubs, setting partial ranges, and callback iteration boundaries.

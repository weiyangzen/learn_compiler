# Research: sources/linux/tools/testing/memblock/tests/alloc_nid_api.h

## Purpose
This header exposes the preferred-NID allocation test suite, the exact-NID range helper, and conditional NUMA runner wrapper.

## Important APIs/data structures
- `int memblock_alloc_nid_checks(void);` runs normal and raw NID allocation tests.
- `int memblock_alloc_exact_nid_range_checks(void);` lets exact-NID tests reuse range scenarios.
- `int __memblock_alloc_nid_numa_checks(void);` is the concrete NUMA runner.
- `memblock_alloc_nid_numa_checks()` is an inline `CONFIG_NUMA` wrapper.

## Control flow
The inline NUMA wrapper calls the concrete runner only when `CONFIG_NUMA` is enabled; otherwise it returns success. All other declarations are passive.

## Dependencies
It includes `common.h` and relies on the build configuration for `CONFIG_NUMA`.

## Integration points
This header is used by both `alloc_nid_api.c` and `alloc_exact_nid_api.c`, making it a small shared contract between preferred-node and exact-node allocation tests.

## Risks
Non-NUMA builds skip NUMA coverage by design. The shared exact range helper means changes here can affect exact-NID test behavior outside this file's implementation.

## Test/build signals
Compile success verifies declaration compatibility. Runtime signals originate in `alloc_nid_api.c` and exact-NID callers that reuse the range helper.

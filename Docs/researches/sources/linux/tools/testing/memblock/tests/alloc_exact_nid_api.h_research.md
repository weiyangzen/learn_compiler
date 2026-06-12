# Research: sources/linux/tools/testing/memblock/tests/alloc_exact_nid_api.h

## Purpose
This header exposes the exact-NID memblock allocation test suite and hides NUMA conditional compilation from callers.

## Important APIs/data structures
- `int memblock_alloc_exact_nid_checks(void);` runs the whole exact-NID suite.
- `int __memblock_alloc_exact_nid_numa_checks(void);` is the concrete NUMA runner implemented in the C file.
- `memblock_alloc_exact_nid_numa_checks()` is an inline wrapper that calls the concrete runner under `CONFIG_NUMA` and returns success as a no-op otherwise.

## Control flow
The header's inline wrapper is the only control-flow element. It allows callers to invoke NUMA tests unconditionally while compiling cleanly when NUMA support is absent.

## Dependencies
It includes `common.h` and depends on `CONFIG_NUMA` being visible from the build configuration.

## Integration points
`alloc_exact_nid_api.c` includes this header for its public declarations. The overall memblock test runner can call `memblock_alloc_exact_nid_checks()` without needing to know whether NUMA-specific checks are compiled.

## Risks
The non-NUMA wrapper returns success without executing exact-node NUMA scenarios, so coverage depends on the kernel test configuration. Signature drift between the inline declaration and implementation would cause compile or link failures.

## Test/build signals
Compile success confirms the conditional wrapper matches the implementation. Runtime signals are produced by the C file's assertions when NUMA checks are enabled.

# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_helper_value_access.c

## Purpose
This large suite tests helper access to map values and adjusted map-value pointers. It checks full, partial, empty, out-of-bound, negative, bounded, and unbounded ranges, plus map lookup/update helpers using map-value memory.

## Important APIs/Data Structures
It defines `struct other_val`, `struct test_val`, and multiple hash maps with different value sizes. The tests use `bpf_map_lookup_elem`, `bpf_map_update_elem`, and helper calls that consume pointer-plus-size memory ranges.

## Control Flow
Each naked program obtains a map value pointer, adjusts it by constants, registers, or variables, computes a size, and passes the pointer/size pair to a helper. Accepted cases prove the full adjusted memory range fits; rejected cases expose zero-sized reads, negative sizes, missing max checks, or accesses crossing map value boundaries.

## Dependencies
The file depends on verifier map-value bounds analysis, scalar min/max tracking, helper memory argument metadata, and map helper prototypes. `bpf_misc.h` drives inline assembly and expected verifier outcomes.

## Integration Points
The selftest harness validates a dense matrix of success/failure annotations and exact messages such as invalid map-value access, min value negative, zero-sized read, and unbounded memory access. Map helper tests exercise both generic helper memory access and map API-specific validation.

## Risks
The matrix is sensitive to verifier range precision and to wording of memory diagnostics. Adjusted pointers via variables are especially risky because verifier precision improvements can change whether a range is considered bounded.

## Test/Build Signals
Expected signals include accepted correctly bounded accesses for map and adjusted map pointers, and targeted verifier failures for empty, negative, oversized, unbounded, and wrong-size helper accesses.

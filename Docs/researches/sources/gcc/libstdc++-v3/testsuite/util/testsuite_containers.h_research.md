# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_containers.h

## Purpose
Implements generic compile-time and runtime checks for standard container requirements: nested typedef availability, iterator concept compliance, reverse iteration members, and API/ABI compatibility around associative container `erase` overloads.

## Important APIs/data structures
- Typedef probes: `basic_types`, `reversible_types`, `allocator_aware_types`, `associative_types`, `unordered_types`, `mapped_types`, `adaptor_types`, aggregated by `types<T>`.
- Runtime helpers: `populate`, `reverse_members`, `forward_members_unordered`, `forward_members`, `category_members`, `citerator<T>`.
- Iterator concept checker template `iterator_concept_checks<Iterator, Mutable, Category>`.
- Linkage checks: `linkage_check_cxx98_cxx11_erase` and `linkage_check_cxx98_cxx11_erase_iterators`.
- External erase declarations resolved by `testsuite_shared.cc`.

## Control flow
- Trait-gated base templates either expose expected typedefs or collapse to empty specializations when a property is absent.
- `populate` inserts default-constructed elements only for allocator-aware containers so iterator tests have nonempty data.
- `forward_members` and `category_members` assert consistency between `begin`/`cbegin`, `end`/`cend`, and category-specific operations such as random-access comparisons and arithmetic.
- `forward_members_unordered` performs analogous checks for bucket-local iterators.
- Constructing `citerator<T>` triggers the full runtime iterator/member test stack for `T`.
- The C++11 linkage checks intentionally call both externally compiled C++98 erase helpers and current-translation-unit erase overloads to catch mangling/signature mismatches.

## Dependencies
- `<cassert>`, `<utility>`, Boost concept checks from `<bits/boost_concept_check.h>`.
- Local trait metadata from `<testsuite_container_traits.h>`.
- Declarations matching C++98 definitions in `testsuite_shared.cc`.

## Integration points
- Used by generic container tests to validate that a candidate container meets standard named requirements with minimal test-specific code.
- Depends on `traits<T>` from `testsuite_container_traits.h` to select valid checks.
- ABI/linkage checks explicitly integrate with a separate C++98-built object file.

## Risks
- Assumes containers can be default-constructed and sometimes populated with `value_type()`, which may not hold for arbitrary user-defined test containers.
- Assertions abort on failure, so diagnostics can be sparse without additional harness context.
- Cross-standard linkage checks are intentionally brittle and rely on building the companion object with the expected language mode.

## Test/build signals
- Requires C++11 or later; pre-C++11 builds intentionally error out.
- Mixture of compile-time concept checks and runtime `assert` calls means failures can appear at either stage.
- External erase declarations are a direct signal that build systems must link this header’s consumers with `testsuite_shared.cc`.

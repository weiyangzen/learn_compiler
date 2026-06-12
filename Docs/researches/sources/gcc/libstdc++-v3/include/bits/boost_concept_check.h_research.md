# Research: sources/gcc/libstdc++-v3/include/bits/boost_concept_check.h

## Purpose
This header provides legacy concept-checking infrastructure derived from older Boost concept checks. It predates C++20 concepts and encodes semantic requirements as template instantiations whose `__constraints()` members force the compiler to validate operations, nested types, and iterator/container capabilities used by libstdc++ algorithms and containers.

## Important APIs/data structures
- `__function_requires<_Concept>()`: the core trigger that takes the address of `_Concept::__constraints`, forcing instantiation of a concept-check struct.
- Macro families:
  - `_GLIBCXX_CLASS_REQUIRES`
  - `_GLIBCXX_CLASS_REQUIRES2`
  - `_GLIBCXX_CLASS_REQUIRES3`
  - `_GLIBCXX_CLASS_REQUIRES4`
  These build typedef-based instantiation checks for one to four template arguments.
- Primitive concept helpers:
  - `_Aux_require_same` and `_SameTypeConcept`
  - `_IntegerConcept`, `_SignedIntegerConcept`, `_UnsignedIntegerConcept`
  - `_DefaultConstructibleConcept`, `_AssignableConcept`, `_CopyConstructibleConcept`, `_SGIAssignableConcept`, `_ConvertibleConcept`
  - `_EqualityComparableConcept`, `_LessThanComparableConcept`, `_ComparableConcept`
- Function object concepts:
  - `_GeneratorConcept`
  - `_UnaryFunctionConcept`
  - `_BinaryFunctionConcept`
  - `_UnaryPredicateConcept`
  - `_BinaryPredicateConcept`
  - `_Const_BinaryPredicateConcept`
- Iterator concepts:
  - `_TrivialIteratorConcept`
  - `_InputIteratorConcept`
  - `_OutputIteratorConcept`
  - `_ForwardIteratorConcept`
  - `_BidirectionalIteratorConcept`
  - `_RandomAccessIteratorConcept`
  - mutable counterparts for forward/bidirectional/random-access iterators
  - `_ForwardIteratorReferenceConcept` and `_Mutable_ForwardIteratorReferenceConcept`
  - `_Is_vector_bool_iterator` special cases for `vector<bool>` and debug iterators
- Container/sequence concepts:
  - `_ContainerConcept`, `_Mutable_ContainerConcept`
  - `_ForwardContainerConcept`, `_Mutable_ForwardContainerConcept`
  - `_ReversibleContainerConcept`, `_Mutable_ReversibleContainerConcept`
  - `_RandomAccessContainerConcept`, `_Mutable_RandomAccessContainerConcept`
  - `_SequenceConcept`, `_FrontInsertionSequenceConcept`, `_BackInsertionSequenceConcept`

## Control flow
- Most checks are compile-time-only and have no intended runtime effect. `__function_requires` forms a pointer-to-member to `__constraints`, which is enough to instantiate the concept type.
- Each concept struct encodes requirements by writing expressions that must compile:
  - construction and assignment concepts declare objects and perform assignments/copies,
  - predicate concepts route results through `__aux_require_boolean_expr`,
  - iterator concepts validate `iterator_traits` typedefs and required operators,
  - container concepts validate member types plus methods such as `begin`, `end`, `size`, `swap`, `insert`, `erase`, `front`, `back`, `rbegin`, and indexing.
- The iterator layer is incremental:
  - `_TrivialIteratorConcept` checks dereference, equality, and assignability,
  - `_InputIteratorConcept` adds traits and increment operators,
  - `_ForwardIteratorConcept` adds default construction, category conversion, and stable-reference assumptions,
  - `_BidirectionalIteratorConcept` adds decrement,
  - `_RandomAccessIteratorConcept` adds arithmetic, difference, and indexing.
- `vector<bool>` gets explicit exceptions through `_Is_vector_bool_iterator` and specialized forward-reference concept checks, because its proxy reference type would fail strict “real reference” validation.
- Some integer concepts intentionally fail late: the unspecialized `_IntegerConcept` variants call undefined error functions, which the comment notes can degrade into link-time errors instead of cleaner compile-time diagnostics.

## Dependencies
- Direct includes:
  - `<bits/c++config.h>`
  - `<bits/stl_iterator_base_types.h>`
- Forward declarations integrate with libstdc++ internals:
  - `std::_Bit_iterator`
  - `std::_Bit_const_iterator`
  - `__gnu_debug::_Safe_iterator`
- The file also relies on:
  - `std::iterator_traits`
  - iterator category tags
  - `std::is_reference` under C++11+
  - GCC diagnostic pragmas to suppress warnings from the intentionally odd compile-time probing patterns

## Integration points
- Public standard headers such as `<iterator>` can include this internal header to enforce old-style semantic requirements inside templates.
- The macros allow libstdc++ components to inject requirements into class bodies without fully rewriting the concept-check boilerplate.
- Debug-mode iterator types are explicitly recognized so the same checks can be reused in both normal and debug builds.
- The `vector<bool>` exceptions are a concrete integration point between the generic concept framework and a known non-standard iterator proxy design inside libstdc++.

## Risks
- This is legacy infrastructure. In modern codebases it coexists uneasily with newer language features, so maintenance can drift if some templates use C++20 concepts while others still rely on these probes.
- Diagnostics are not uniformly clean:
  - some failures are expression-substitution style compile errors,
  - integer-type failures can become link errors,
  - macro-generated typedef checks can be opaque to users.
- The file deliberately suppresses several warnings and uses unusual constructs like unused typedefs and fake variables. Those techniques are necessary for the pattern, but they also make the code brittle under toolchain changes.
- `vector<bool>` is treated as a special exemption from strict forward-iterator reference rules, which preserves compatibility but weakens conceptual purity.

## Test/build signals
- Build-mode sensitivity is explicit:
  - the `_GLIBCXX_DEBUG` branch changes the namespace alias used to identify `vector<bool>` iterators,
  - C++11 enables the stricter `static_assert`-based forward-iterator reference requirement.
- The file is dominated by compile-time checks rather than runtime logic, so successful instantiation in dependent templates is the primary build signal.
- Diagnostic pragmas for `-Wunused-local-typedefs` and `-Wlong-long` show this header is expected to trigger warnings during normal analysis unless the implementation actively suppresses them.

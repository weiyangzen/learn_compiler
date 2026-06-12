# Research: sources/gcc/libstdc++-v3/src/c++98/concept-inst.cc

## Purpose
This translation unit forces explicit instantiation of libstdc++ concept-check helper templates for the old string ABI. Its job is not runtime behavior, but making sure required concept-check symbols exist in the library when `_GLIBCXX_CONCEPT_CHECKS` is enabled.

## Important APIs/Data Structures
- `__function_requires<T>()`: instantiation target for concept enforcement helpers.
- `__aux_require_boolean_expr<bool>`: explicitly instantiated boolean-expression checker.
- Concept templates such as `_ConvertibleConcept`, `_InputIteratorConcept`, `_LessThanComparableConcept`, `_OutputIteratorConcept`, and `_RandomAccessIteratorConcept`.
- Iterator/string types used as instantiation operands, including raw pointers, `std::ostreambuf_iterator`, and `__gnu_cxx::__normal_iterator`.

## Control Flow
The file has no runtime path. Preprocessor guards decide whether anything is emitted:
- `_GLIBCXX_USE_CXX11_ABI 0` selects the legacy ABI surface.
- `_GLIBCXX_CONCEPT_CHECKS` gates all explicit instantiations.
- Optional wide-character instantiations are added under `_GLIBCXX_USE_WCHAR_T`.

## Dependencies
- `<bits/concept_check.h>` provides the concept machinery.
- `<memory>`, `<iterator>`, and `<ostream>` provide operand types used in the instantiated templates.

## Integration Points
- Supplies symbols consumed by headers and checked code paths elsewhere in libstdc++ when concept checks are compiled in.
- Relies on implicit template instantiation for the transitive closure of simpler concept checks, as noted in the file comment.

## Risks
- If `_GLIBCXX_CONCEPT_CHECKS` is disabled, this file contributes no symbols.
- ABI choice is fixed to the old string ABI here; mixing expectations across ABI partitions would be fragile.
- Coverage is limited to the explicitly named seed concepts and types.

## Test/Build Signals
- Must be compiled with template instantiation enabled so dependent concept helpers are emitted.
- The source comment explicitly expects `-fimplicit-templates`.
- Successful linkage is the main signal; there is no internal runtime test path.

# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_array_ref.h

## Purpose
Implements a small non-owning array-view type similar to LLVM's `ArrayRef`. It gives sanitizer code a zero-allocation way to pass contiguous data plus length through APIs without templating every call site on container types.

## Important APIs/Data Structures
- `template <typename T> class ArrayRef`: stores `begin_` and `end_` pointers.
- Constructors accept pointer pairs, pointer plus length, C arrays, arbitrary containers exposing `data()` and `size()`, or a single element.
- Core accessors: `data`, `begin`, `end`, `empty`, `size`, `operator[]`.
- Slice helpers: `slice`, `drop_front`, `drop_back`, `take_front`, `take_back`.
- Comparison helpers: `equals`, global `operator==`, global `operator!=`.

## Control Flow
The type is intentionally passive. All operations are small pointer arithmetic or element-wise loops. `equals` checks length first, then compares elements one by one. Slice helpers assert bounds with `DCHECK` and return new `ArrayRef` instances referencing the same backing storage.

## Dependencies
- `sanitizer_internal_defs.h` for `uptr` and `DCHECK` macros.
- Relies only on the source container exposing `.data()` and `.size()` for the generic constructor.

## Integration Points
Useful anywhere in sanitizer code that wants to accept arrays, internal vectors, or single-element buffers through one interface without copying. Because it is trivially copyable and non-owning, it is a good fit for transient parsing, symbolization, and metadata-walking helpers.

## Risks
- Lifetime is entirely external; storing an `ArrayRef` past the backing buffer lifetime is unsafe.
- The generic container constructor assumes `data()` and `size()` semantics compatible with contiguous storage.
- `data()` returns `nullptr` for empty arrays even if `begin_` is non-null, which is convenient but can surprise code that treats a zero-length non-null buffer as meaningful.

## Test/Build Signals
This header is best validated by unit tests covering construction from arrays and containers, slicing boundaries, and equality semantics. Widespread successful inclusion across libsanitizer also matters because the templated generic constructor can surface compile errors only at use sites.

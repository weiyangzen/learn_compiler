# Research: sources/llvm-project/libcxx/include/__flat_map/utils.h

## Purpose

`utils.h` provides shared implementation helpers for `flat_map` and `flat_multimap`. The helpers centralize synchronized key/value insertion and append logic for containers implemented as two parallel sequence containers.

## Important APIs and Data Structures

- `struct __flat_map_utils` is a friendable utility class rather than a namespace.
- `__emplace_exact_pos` inserts a key and mapped value at exact corresponding positions and returns the map iterator.
- `__append` has a generic pair-like iterator overload that appends by materializing `value_type`.
- `__append` has a product-iterator overload that inserts key and mapped iterator ranges separately through `__product_iterator_traits`.

## Control Flow

`__emplace_exact_pos` first emplaces the key. If key emplacement fails and the key container lacks a strong emplacement guarantee, it clears the whole map. After successful key insertion, it tries to emplace the mapped value. If mapped emplacement fails, it either erases the just-inserted key when the mapped container has strong safety or clears the map when the resulting state is uncertain.

Generic append loops over input values, moves the key into `keys` and the mapped object into `values`, and counts appended elements. Product-iterator append inserts key and mapped subranges independently and returns the number of key elements added.

## Dependencies

The file depends on product-iterator traits, container traits for exception-safety and reservability knowledge, exception guards, forwarding/move utilities, and vector container-trait support.

## Integration Points

`flat_map` uses these helpers in `try_emplace`, hint insertion, range insertion, and erase-like invariant maintenance. `flat_multimap` uses the same helpers for exact-position emplacement and bulk append-before-merge paths. Friendship grants access to private `__containers_`.

## Risks

Partial mutation across two containers is the key risk. If rollback fails or a container lacks a strong guarantee, clearing the entire map is the chosen invariant-preserving fallback. Product-iterator append assumes both projected ranges describe the same number of elements; misuse can desynchronize the two containers.

## Test/Build Signals

Signals include exception-safety tests for key and mapped emplacement failures, product-iterator range insertion through zipped flat-map iterators, correct append counts, preserved key/value alignment after bulk insertion, and compilation for containers with and without strong emplacement guarantees.

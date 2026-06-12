# Research: sources/gcc/libstdc++-v3/include/debug/functions.h

## Purpose
This header provides the function-level logic behind libstdc++ debug checks. The macros in `debug/macros.h` use these helpers to validate ranges, sortedness, partitioning, heap properties, and self-insertion hazards.

## Important APIs/Data Structures
Important pieces include `_Insert_range_from_self_is_safe`, `_Is_contiguous_sequence`, `__check_valid_range`, the `__foreign_iterator` helper family, `__check_sorted`, `__check_sorted_set`, `__check_partitioned_lower`, `__check_partitioned_upper`, and the irreflexive-ordering helpers `__is_irreflexive` and `__is_irreflexive_pred`.

## Control Flow
The header starts by wiring in helper traits and the formatter layer. Range validation paths avoid heavy checks during constant evaluation. Self-insertion detection dispatches across several overload sets: safe iterators from the same sequence are compared directly, contiguous sequences inspect underlying addresses, and non-contiguous or unknown iterators conservatively pass. Sortedness and partitioning checks dispatch on iterator category so forward/random-access iterators get real validation while input iterators usually return true because they cannot be safely multi-pass inspected.

## Dependencies
Direct dependencies are `<bits/stl_function.h>`, `<bits/stl_iterator.h>` and `<type_traits>` for modern modes, plus `debug/helper_functions.h` and `debug/formatter.h`.

## Integration Points
This file is included by `debug/debug.h` and supplies the implementations that `debug/macros.h` names. It also depends on safe-iterator and safe-sequence contracts defined elsewhere in the debug subsystem.

## Risks
Many checks are intentionally conservative and sometimes return true when precise validation is impossible, especially for input iterators or unknown non-debug iterators. That is necessary for usability but means debug mode is not a proof system. Correctness also depends on sequence contiguity traits and safe-iterator metadata being accurate.

## Test/Build Signals
Targeted tests should exercise same-container insertion, foreign-range insertion, unsorted ranges, partition violations, and comparator irreflexivity. Constant-evaluation cases are also worth covering because some checks intentionally disable themselves there.

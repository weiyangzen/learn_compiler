# Research: sources/linux/include/linux/util_macros.h

## Purpose
Collects small generic helper macros used across the kernel for conditional iteration, closest-value search, pointer conversion, optional pointers, and bounds checks against variables.

## Important APIs/Data Structures
Exports `for_each_if`, `find_closest`, `find_closest_descending`, `PTR_IF`, `u64_to_user_ptr`, and `is_insidevar`. The closest-value macros expect sorted arrays and use type checks plus array-size information.

## Control Flow
These are compile-time or inline macro helpers. `find_closest` variants iterate through arrays until the closest threshold is found. `PTR_IF` selects a pointer or NULL. `u64_to_user_ptr` performs a userspace pointer cast through `uintptr_t`. `is_insidevar` checks whether a pointer range lies inside a variable object.

## Dependencies
Includes compiler attributes, math, typecheck, and stddef helpers. It relies on kernel macro infrastructure for `ARRAY_SIZE`, type checking, and pointer arithmetic semantics.

## Integration Points
Used by drivers and core code needing compact generic helpers without creating local ad hoc versions. The user-pointer helper is often used around ioctl or ABI structures carrying 64-bit addresses.

## Risks
Closest-value macros assume correct sort order and non-empty arrays. Pointer arithmetic in `is_insidevar` must be used only for object bounds checks, not lifetime validation. `u64_to_user_ptr` does not validate userspace memory; accessors must still be used.

## Test/Build Signals
Build signals are broad allmodconfig-style macro expansion coverage. Unit-style compile tests should include ascending and descending search arrays, type mismatch detection, null pointer selection, and sparse/user-pointer diagnostics.

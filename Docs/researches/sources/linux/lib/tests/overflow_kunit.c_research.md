# Research: sources/linux/lib/tests/overflow_kunit.c

## Purpose
This file is a broad KUnit suite for arithmetic overflow helpers, wrapping arithmetic, shift overflow, allocation-size helpers, type-range helpers, and stack flexible-array macros.

## Important APIs/Data Structures
- `DEFINE_TEST_ARRAY*` tables encode operands, expected add/sub/mul results, and overflow booleans for integer widths and mixed result types.
- `check_one_op()` validates `check_{add,sub,mul}_overflow()` plus `wrapping_{add,sub,mul}()`.
- `check_self_op()` validates `wrapping_assign_add()` and `wrapping_assign_sub()` side-effect behavior.
- Shift helpers test `check_shl_overflow()`.
- Allocation tests cover `kmalloc`, `kzalloc`, `vmalloc`-style helpers, `kvmalloc`, and devm allocation wrappers.
- Size/type sections cover `size_add`, `size_mul`, `array_size`, `struct_size`, `__overflows_type`, `overflows_type`, `__same_type`, `castable_to_type`, `DEFINE_FLEX`, and `DEFINE_RAW_FLEX`.

## Control Flow
Macro-generated test functions iterate over static operand tables for signed and unsigned integer types. Shift tests are grouped into sane, overflow, truncation, and nonsensical inputs. Allocation tests validate overflow rejection by requesting impossible sizes. Size-helper and type-helper tests enumerate representative boundary cases and side-effect checks. The final flexible-array test constructs stack flex objects and validates struct/member sizes, including `__counted_by` behavior when compiler support is present.

## Dependencies
The file depends on KUnit, KUnit device support for devm allocation, core overflow helpers, slab/vmalloc allocation, type limits, and compiler/Kconfig feature macros such as `CONFIG_CC_IS_CLANG`, `BITS_PER_LONG`, and `CONFIG_CC_HAS_COUNTED_BY`.

## Integration Points
The suite registers as `overflow`. It directly protects shared helper macros in `<linux/overflow.h>` and allocation-size hardening behavior used throughout the kernel.

## Risks
Some cases are skipped for older Clang or 64-bit operations on 32-bit hosts due to unwanted compiler libcalls. Allocation tests rely on impossible sizes returning failure without noisy warnings. Type and flex-array behavior can vary with compiler features, especially counted-by support.

## Test/Build Signals
Passing output includes arithmetic tables, shift groups, allocation overflow checks, size-helper checks, type-helper checks, and flex-array checks. Failures generally include the operator, type, expected overflow state, or size expression that diverged.

# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/availability.py

## Purpose
This module defines lit features for libc++ availability and back-deployment testing.

## Important APIs and Data Structures
It exports `features`, a list of `Feature` objects. The first family defines internal `_target-has-llvm-NN` features by evaluating `lit.BooleanExpression` rules against available target features. The second family creates `using-built-library-before-llvm-NN`. The final family creates `availability-...-missing` features for facilities such as `char8_t_support`, floating-point `to_chars`/`from_chars`, verbose abort, PMR, print, and TZDB.

## Control Flow
At import time, static `Feature` objects are created. During lit configuration, each predicate evaluates against `cfg.available_features`. Later features depend on earlier compiler/platform/stdlib features and on `_target-has-llvm-*` features added by this same list.

## Dependencies
It imports `Feature` from `libcxx.test.dsl` and `BooleanExpression` from lit. It depends on available features such as `target=...`, `stdlib=system`, `stdlib=apple-libc++`, and `libcpp-has-no-availability-markup`.

## Integration Points
Tests use these features in `XFAIL`, `UNSUPPORTED`, or `REQUIRES` annotations to handle deployment targets where headers expose declarations but the built library lacks symbols, or where availability markup should diagnose use.

## Risks
The mapping between LLVM releases and vendor OS target triples is manually encoded and can drift. Placeholder rules for newer LLVM levels use `TBD`, so they need maintenance before use. Boolean expressions require previous features to have been added in the right order.

## Test/Build Signals
Signals include expected availability features appearing for Apple/system-library deployment configurations and not appearing for current built libraries. Verify tests for unavailable APIs should require the corresponding `availability-...-missing` feature.

# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.nonmember/comparison_ops.verify.cpp

## Purpose
Negative compile test ensuring path comparison operators are not available for two merely path-convertible objects.

## Important APIs/Data Structures
Path comparison operators, implicit conversion to `path`, and expected-error diagnostics.

## Control Flow
The test applies `==`, `!=`, `<`, `<=`, `>`, and `>=` to two `ConvToPath` values and expects invalid-operand diagnostics for each.

## Dependencies
Depends on `<filesystem>` and verify-mode expected diagnostics.

## Integration Points
Protects path comparison overload participation and prevents broad implicit-conversion operators from affecting unrelated types.

## Risks
Permissive comparison overloads can create surprising overload resolution and ambiguous comparisons.

## Test/Build Signals
Compile test passes only if all expected errors are produced.

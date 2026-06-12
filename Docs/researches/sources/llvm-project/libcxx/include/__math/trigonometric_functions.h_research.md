# Research: sources/llvm-project/libcxx/include/__math/trigonometric_functions.h

## Purpose
Defines internal overloads for basic trigonometric functions `cos`, `sin`, and `tan`.

## Important APIs/Data Structures
Provides `float`, `double`, `long double`, and integral overloads returning `double`.

## Control Flow
Each overload directly forwards to the matching compiler builtin; integral overloads are SFINAE-selected and use the double builtin path.

## Dependencies
Uses `__config`, `enable_if`, and `is_integral`.

## Integration Points
Backs public `<cmath>` trigonometric overloads in libc++.

## Risks
Accuracy, argument reduction, and exceptional behavior are delegated to builtins. Integral overloads must not collide with floating overloads.

## Test/Build Signals
Tests should cover overload selection, common angles, huge arguments, infinities, NaNs, and integral inputs.

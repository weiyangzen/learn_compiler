# Research: sources/llvm-project/libcxx/include/__chrono/literals.h

## Purpose

Adds C++20 calendar user-defined literals for days and years.

## Important APIs and Data Structures

Defines `operatord(unsigned long long)` returning `chrono::day` and `operatory(unsigned long long)` returning `chrono::year`, then hoists `chrono_literals` into `std::chrono`.

## Control Flow

Literal operators perform simple narrowing casts to the representation types; validity is left to `day::ok()` and `year::ok()`.

## Dependencies

Depends on `day`, `year`, and config.

## Integration Points

Complements duration literals from `duration.h` and enables calendar expressions like `2024y` and `15d`.

## Risks

Large literal values can produce invalid calendar objects by design. Namespace hoisting must not conflict with duration literals.

## Test/Build Signals

Tests should cover literal availability in C++20, namespace lookup through `std::literals::chrono_literals` and `std::chrono`, invalid values, and older-mode absence.

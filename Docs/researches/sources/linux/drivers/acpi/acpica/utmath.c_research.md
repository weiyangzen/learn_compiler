# Research: sources/linux/drivers/acpi/acpica/utmath.c

## Purpose
This file provides ACPICA's low-level integer arithmetic helpers for multiplication, shifts, and division on 64-bit values. Its main role is to keep the interpreter and related utilities working on platforms that may lack native 64-bit math support.

## Important APIs/Data Structures
The core APIs are `acpi_ut_short_multiply()`, `acpi_ut_short_shift_left()`, `acpi_ut_short_shift_right()`, `acpi_ut_short_divide()`, and `acpi_ut_divide()`. `union uint64_overlay` and its paired `struct uint64_struct` let the code split a `u64` into `hi`/`lo` 32-bit halves for software arithmetic.

## Control Flow
Each helper first validates edge cases, especially divide-by-zero for the divide paths, then either uses manual 32-bit chunk arithmetic or falls back to native operators under `ACPI_USE_NATIVE_MATH64` and `ACPI_USE_NATIVE_DIVIDE`. The full divide path has two branches: a simpler 64-by-32 path when the divisor's high half is zero, and a normalized partial-division path for full 64-bit divisors.

## Dependencies
The implementation depends on ACPICA status/error macros, tracing macros, and arithmetic helper macros such as `ACPI_MUL_64_BY_32`, `ACPI_DIV_64_BY_32`, and `ACPI_SHIFT_*`. It does not own any global state beyond reporting errors through ACPICA logging.

## Integration Points
These helpers underpin other ACPICA conversion and formatting code, especially number parsing/printing and AML arithmetic support. The exported behavior is intentionally small and deterministic so higher layers can rely on `AE_OK` versus `AE_AML_DIVIDE_BY_ZERO` without caring which arithmetic backend was compiled in.

## Risks
The manual 64-bit divide path is the most delicate area because it reconstructs quotient and remainder via normalization and correction steps, so subtle arithmetic bugs would affect many unrelated subsystems. Build-time switching between native and non-native math also means platform-specific behavior must remain equivalent across both implementations.

## Test/Build Signals
Key build signals are the `ACPI_USE_NATIVE_MATH64` and `ACPI_USE_NATIVE_DIVIDE` conditionals, which select between software and native implementations. Useful runtime checks are divide-by-zero handling, large-value multiply/divide cases, shift counts crossing the 32-bit boundary, and parity between native and fallback results on the same inputs.

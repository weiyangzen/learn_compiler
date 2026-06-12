# Research: sources/gcc/libstdc++-v3/include/bits/chrono.h

## Purpose
`bits/chrono.h` is libstdc++'s core `<chrono>` implementation header. It defines the fundamental `std::chrono::duration` and `std::chrono::time_point` templates, their arithmetic/comparison/conversion helpers, standard duration aliases, hosted clock types, user-defined literals, and internal bridges such as `filesystem::__file_clock` and timeout conversion helpers used by sleep/thread primitives.

## Important APIs/Data Structures
- `chrono::duration<_Rep, _Period>` is the central value type. It stores a single representation field `__r`, constrains `_Rep` and `_Period` with `static_assert`, exposes `count()`, arithmetic assignment operators, `%` for integral reps, and `zero/min/max`.
- `chrono::time_point<_Clock, _Dur>` wraps a duration since epoch and provides `time_since_epoch()`, arithmetic with durations, comparison, and `min/max`.
- `duration_cast`, `time_point_cast`, `floor`, `ceil`, `round`, and `abs` provide type-safe conversions. `__duration_cast_impl` selects optimized multiply/divide paths depending on whether the ratio numerator or denominator is `1`.
- `common_type` specializations for `duration` and `time_point` normalize mixed arithmetic through GCD-based ratio combination.
- `treat_as_floating_point` and `is_clock`/`is_clock_v` control conversion and concept-style detection for user-defined reps and clocks.
- Standard aliases include `nanoseconds`, `microseconds`, `milliseconds`, `seconds`, `minutes`, `hours`, and in C++20 `days`, `weeks`, `months`, `years`.
- Hosted clocks: `system_clock`, `steady_clock`, `high_resolution_clock`, plus C++20 aliases `sys_time`, `sys_days`, `file_time`.
- `filesystem::__file_clock` is defined here for hosted C++17+ builds, with `_S_epoch_diff` and `from_sys`/`to_sys` conversion helpers against `system_clock`.
- `__to_timeout_timespec(duration)` and `__to_timeout_timespec(time_point)` convert chrono values to `timespec` with saturation and negative-time handling.

## Control Flow
- Type mixing flows through `common_type` specializations first, so nearly all arithmetic/comparison operators convert operands to a common duration before operating on raw counts.
- `duration_cast` computes `ratio_divide<_Period, _ToDur::period>`, chooses a `__duration_cast_impl` specialization, then performs multiply/divide/trivial copy in the narrowest viable common representation.
- `floor`, `ceil`, and `round` call `duration_cast` first and then adjust the truncated value based on comparisons with the original duration; `round` implements tie-to-even behavior.
- `time_point` conversions are thin wrappers over duration conversions by applying the relevant helper to `time_since_epoch()`.
- UDL operators route integer forms through `__check_overflow` and compile-time parsing from `bits/parse_numbers.h`; floating forms directly construct `duration<long double, period>`.
- `filesystem::__file_clock` conversions shift epochs by `_S_epoch_diff`, using common-type promotion with `seconds` to avoid precision loss at the interface boundary.
- `__to_timeout_timespec` first rejects negative durations, then saturates oversized/floating inputs, splits into seconds and nanoseconds, and clamps `tv_sec`/`tv_nsec` for platform-safe timeout use.

## Dependencies
- Standard headers: `<ratio>`, `<type_traits>`, `<limits>`, hosted `<ctime>`, and in C++20 `<concepts>` and `<compare>`.
- Internal headers: `bits/parse_numbers.h` for literal parsing and `bits/version.h` for feature gating/macros.
- Hosted/platform ties: `timespec`, `time_t`, and `std::time_t` conversions; `filesystem::__file_clock` couples this header to `<filesystem>` internals via forward declaration and later definition.

## Integration Points
- Public `<chrono>` depends on this file for almost all core semantics.
- Threading/sleep code can consume `__to_timeout_timespec` to translate chrono inputs into OS timeout structures.
- `<filesystem>` time APIs integrate through `chrono::file_clock`, `file_time`, and `filesystem::__file_clock`.
- `<format>`/chrono formatting code in `bits/chrono_io.h` builds on the duration/time_point/calendar aliases declared here.
- User-defined clocks and numeric reps plug in via `is_clock`, `treat_as_floating_point`, and the generic `duration`/`time_point` templates.

## Risks
- Ratio arithmetic and representation conversions rely on compile-time integer math; overflow is intentionally excluded from overload resolution in some paths, but custom reps/periods still create edge-case risk.
- `round` and `%` behavior differ for floating vs integral reps, so user-defined numeric types must specialize `treat_as_floating_point` correctly or semantics will be wrong.
- `filesystem::__file_clock` hardcodes an epoch chosen to fit ext4-like ranges; consumers assuming Unix epoch semantics at the file-clock layer would be incorrect.
- Timeout conversion deliberately saturates and truncates, which is safe for blocking APIs but can hide caller overflow/precision mistakes.
- Feature surface changes heavily with language mode and hosted/freestanding configuration, so downstream code must respect the `__cplusplus` and `_GLIBCXX_HOSTED` gates.

## Test/Build Signals
- The header is active only for `__cplusplus >= 201103L`; major sections additionally require C++14, C++17, or C++20.
- `_GLIBCXX_HOSTED` gates clocks needing C library/OS support and the timeout conversion helpers.
- `__cpp_lib_concepts`, `__cpp_lib_three_way_comparison`, and `__glibcxx_chrono_udls` control modern API variants.
- Multiple `_GLIBCXX_RESOLVE_LIB_DEFECTS` comments indicate behavior is shaped by specific LWG defect resolutions, which is a strong signal that regression tests should target conversion participation, custom reps, and formatting-visible clock traits.

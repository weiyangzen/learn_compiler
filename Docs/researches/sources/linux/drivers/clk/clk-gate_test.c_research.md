# Research: sources/linux/drivers/clk/clk-gate_test.c

## Purpose
Provides KUnit coverage for the generic gate clock helper from `clk-gate.c`. The tests focus on registration semantics, parent linkage, gate-bit programming, inverted polarity, hiword-mask writes, and enabled-state queries.

## Important APIs/data structures
- `struct clk_gate_test_context`: per-test fixture holding fake MMIO storage, a registered gate `clk_hw`, and its parent `clk_hw`.
- KUnit suites:
  `clk_gate_register_test_suite`, `clk_gate_test_suite`, `clk_gate_test_invert_suite`, `clk_gate_test_hiword_suite`, and `clk_gate_test_enabled_suite`.
- Helper registrations used as test scaffolding:
  `clk_hw_register_fixed_rate()`, `clk_hw_register_gate*()`, and `clk_hw_unregister_*()`.

## Control flow
- Registration tests construct standalone gates with parent name, parent data, parent hw, and device contexts, then assert the resulting framework metadata.
- `clk_gate_test_init()` and similar suite initializers allocate a fake register buffer, register a fixed-rate parent, then register a gate clock backed by the fake register.
- Enable/disable tests call `clk_prepare_enable()` / `clk_disable_unprepare()` on the framework clock handle and assert:
  fake register contents, child prepared/enabled state, and propagated parent prepared/enabled state.
- Inverted-polarity tests seed the fake register with the disabled bit pattern, then verify `CLK_GATE_SET_TO_DISABLE` semantics.
- Hiword-mask tests verify write payload encoding uses both the data bit and write-mask bit.
- Final tests bypass transitions and validate `clk_hw_is_enabled()` against raw register state for normal and inverted gates.

## Dependencies
- KUnit (`kunit/test.h`).
- Common clock framework and fixed-rate helpers.
- `platform_device_register_simple()` for one registration-path test.

## Integration points
- Serves as the executable specification for `clk-gate.c`.
- Exercises multiple public registration entry points that outside drivers rely on.

## Risks
- Uses fake little-endian register storage, so these tests do not cover big-endian accessor paths.
- No concurrency coverage; spinlock-related races remain outside the test scope.
- Tests assert framework-visible state but do not model hardware timing or posted write behavior.

## Test/build signals
- `kunit_test_suites(...)` registers five suites, giving explicit build-time and test-time coverage hooks.
- Cases cover invalid hiword registration, parent resolution modes, rate inheritance, normal/inverted gating, hiword writes, and `is_enabled` behavior.

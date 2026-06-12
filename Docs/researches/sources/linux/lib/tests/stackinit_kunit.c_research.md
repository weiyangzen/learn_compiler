# Research: sources/linux/lib/tests/stackinit_kunit.c

## Purpose
This file tests compiler-based stack variable initialization and struct padding exposure under stack auto-init and STRUCTLEAK-related configurations.

## Important APIs/Data Structures
- `check_buf` exfiltrates stack variable bytes from generated leaf functions.
- `fill_start`, `target_start`, `fill_size`, and `target_size` verify that the fill and test calls use comparable stack locations.
- Macro families generate tests for scalar, string, struct, and union variables under zero, no-init, static/dynamic/runtime partial/all initialization, assigned initializers, and copy assignment.
- Test types include packed structs, structs with small/big/trailing padding holes, `__user` member structs, and unions with same or mixed member sizes.

## Control Flow
Generated leaf functions first fill a target stack variable with `FILL_BYTE`, then on a second call copy the variable bytes into `check_buf`. The generated KUnit driver verifies the fill worked, the target region overlaps the same stack frame area, and the final extracted bytes no longer contain the fill byte unless the case is expected to fail. Expected-failure cases call `kunit_skip()` when uninitialized bytes are observed.

## Dependencies
The file depends on KUnit, compiler auto-var-init behavior, stack protector side effects, optimizer hiding, user-pointer annotations, and Kconfig symbols such as `CONFIG_INIT_STACK_NONE`. It has architecture-specific sizing for m68k.

## Integration Points
The suite registers as `stackinit`. It is a compiler and hardening regression test for `-ftrivial-auto-var-init`, `CONFIG_INIT_STACK_ALL_ZERO`, and STRUCTLEAK-style initialization behavior.

## Risks
Results are compiler-, architecture-, and configuration-sensitive. Some tests are expected to fail or skip when instrumentation cannot initialize variables in unreachable switch declaration areas or when copy assignment propagates poisoned padding. Stack-frame layout assumptions are checked but remain delicate.

## Test/Build Signals
Passing output means all non-XFAIL generated cases eliminate the fill byte from extracted stack data. Skips with `XFAIL uninit bytes` are expected for cases marked as known failures under the active configuration.

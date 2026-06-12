# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_rc6.c

## Purpose
This file tests RC6 power-state behavior. It verifies manual RC6 entry/residency and checks that reading `GEN8_RC6_CTX_INFO` from contexts does not provoke GPU resets on affected platforms.

## Important APIs/data structures
- `live_rc6_manual()` and `live_rc6_ctx_wa()` are the public test functions declared in `selftest_rc6.h`.
- `rc6_residency()` sums RC6, RC6p, and RC6pp residency counters where available.
- `__live_rc6_ctx()` emits a `MI_STORE_REGISTER_MEM` read of `GEN8_RC6_CTX_INFO` into the context timeline HWSP.
- `randomised_engines()` builds a shuffled engine list for coverage order randomization.

## Control flow
`live_rc6_manual()` skips unsupported/disabled RC6 cases, gets runtime PM, disables RC6 and verifies residency does not increase during a one-second sleep, then parks RC6 manually, measures residency and optional RAPL power, and verifies residency and power behavior before unparking. `live_rc6_ctx_wa()` runs on Gen8+ hardware, creates sacrificial contexts per randomized engine, emits a CTX_INFO read twice, waits for GT idle, and checks reset counts did not change.

## Dependencies
- i915 RC6, RPS, context, engine PM, GT request, ring, uncore, and runtime PM helpers.
- Selftest random helpers and RAPL power measurement support.

## Integration points
- Exercises low-power GT parking/unparking and validates interaction between RC6 state, uncore forcewake flushing, and request execution.
- The CTX_INFO test protects a workaround-sensitive path where a register read can disturb RC6 behavior.

## Risks
- RAPL availability and platform power management behavior vary; the power comparison is conditional.
- Residency and power measurements are timing-sensitive and may be affected by firmware throttling or platform-specific RC6 implementations.
- Valleyview/Cherryview are skipped because their PCU decouples RC6 from manual control.

## Test/build signals
- Build signal: compiles with RC6/RPS/context APIs and `selftest_rc6.h`.
- Runtime success includes no RC6 residency growth while disabled, positive residency while parked, RC6 power lower than RC0 when measured, and unchanged engine reset counters after CTX_INFO reads.

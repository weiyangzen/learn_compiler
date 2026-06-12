# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_rps.c

## Purpose
This file implements live selftests for Render Power States frequency control. It verifies manual frequency programming, RPS clock intervals, command-stream frequency scaling, RPS interrupts, power scaling, and dynamic reclocking under load.

## Important APIs/data structures
- Public tests declared in `selftest_rps.h`: `live_rps_control()`, `live_rps_clock_interval()`, `live_rps_frequency_cs()`, `live_rps_frequency_srm()`, `live_rps_power()`, `live_rps_interrupt()`, and `live_rps_dynamic()`.
- `create_spin_counter()` builds a looping batch that increments CS GPRs and optionally stores counts to memory.
- `rps_set_check()` programs a frequency and waits for `read_cagf()` to converge.
- Measurement helpers include `measure_frequency_at()`, `measure_cs_frequency_at()`, `measure_power_at()`, and interrupt helpers `__rps_up_interrupt()`/`__rps_down_interrupt()`.

## Control flow
Most tests skip when RPS is disabled or the graphics generation lacks required support. Several temporarily replace `rps->work.func` with `dummy_rps_work` so automatic governor work does not interfere. Spinner-based tests hold engines busy while setting min/max frequencies, measuring actual frequency or counter rate, and then restoring idle state.

Clock-interval tests manually program RPS evaluation registers and compare hardware interval ticks with wall time. Frequency tests run a GPU counter loop and verify measured count rates scale with requested min/max frequencies. Interrupt tests force busy and idle conditions to expect UP and DOWN PM interrupts. Power tests use RAPL when available to verify lower frequency conserves power. Dynamic tests let normal RPS logic reclock under spinner load and after idle.

## Dependencies
- i915 RPS, RC6, GT PM, engine PM, uncore registers, command streamer, request, ring, and heartbeat helpers.
- Selftest spinner and flush helpers, RAPL measurement, Linux PM QoS, sorting, and timing APIs.

## Integration points
- Validates both direct RPS control and automatic RPS integration with interrupts/timers and RC6.
- Uses engine kernel contexts and command-stream GPR loops to correlate software frequency requests with observed GPU execution rate.
- Shares measurement helpers with SLPC selftests through non-static declarations in `selftest_rps.h` for live test registration.

## Risks
- Frequency and power measurements are inherently noisy and can be affected by PCU throttling, CPU C-states, thermal limits, and RAPL availability.
- The test disables normal RPS work and RC6 in places; cleanup must restore work functions and power states.
- Some errors are reported as diagnostic interruptions to continue gathering data, so logs matter in addition to return codes.

## Test/build signals
- Build signal: compiles with RPS register definitions, GT clock utilities, and selftest helpers.
- Runtime success includes controllable min/max frequencies, interval ticks within tolerance, counter-rate scaling, expected PM interrupts, lower power at lower frequency when measurable, and dynamic reclocking from min to max and back.

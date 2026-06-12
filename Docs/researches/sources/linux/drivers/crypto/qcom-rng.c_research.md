# Research: sources/linux/drivers/crypto/qcom-rng.c

## Purpose
Implements a Qualcomm PRNG/TRNG driver that serves both the Linux crypto RNG API (`stdrng`) and, on newer hardware, the hwrng framework. It abstracts several Qualcomm compatible strings with slightly different initialization behavior.

## Important APIs/Data Structures
- `struct qcom_rng`: device state with mutex, MMIO base, optional clock, hwrng object, and match-data pointer.
- `struct qcom_rng_ctx`: per-transform wrapper pointing back to the singleton device.
- `struct qcom_rng_match_data`: declares whether initial hardware programming is needed and whether hwrng registration is supported.
- Main functions:
  - `qcom_rng_read()`
  - `qcom_rng_generate()`
  - `qcom_rng_enable()`
  - `qcom_rng_init()`
  - `qcom_rng_probe()` / `qcom_rng_remove()`

## Control Flow
- Probe allocates device state, maps registers, acquires the optional `core` clock, stores match data from OF/ACPI, and sets the global `qcom_rng_dev`.
- The crypto RNG registration exposes `stdrng` with `qcom_rng_init()` as the transform initializer.
- `qcom_rng_init()` optionally calls `qcom_rng_enable()` unless the matched hardware is already initialized externally.
- A generate request enables the clock, locks the device mutex, loops in `qcom_rng_read()` waiting for `PRNG_STATUS_DATA_AVAIL`, copies words out of `PRNG_DATA_OUT`, then disables the clock.
- If `hwrng_support` is true, probe also registers an `hwrng` wrapper that directly reuses `qcom_rng_read()`.

## Dependencies
- Uses Linux crypto RNG internals, hwrng core, platform bus, OF/ACPI match tables, polling helpers, and optional clocks.
- Assumes a singleton device via global `qcom_rng_dev`; transforms do not carry per-instance routing.

## Integration Points
- Registers as crypto RNG driver name `qcom-rng` and algorithm name `stdrng`.
- Supports compatible strings `qcom,prng`, `qcom,prng-ee`, and `qcom,trng`, plus ACPI ID `QCOM8160`.
- For TRNG-capable devices, also exports entropy through `devm_hwrng_register()`.

## Risks
- The singleton `qcom_rng_dev` means multiple devices would race for the single active transform backing pointer.
- `qcom_rng_read()` treats a returned zero word as invalid and errors out, which is a policy choice that assumes the hardware never legitimately emits zero.
- Clock enable/disable happens per request; failures there fully block entropy generation.

## Test/Build Signals
- Probe-time registration of both crypto RNG and optional hwrng is the main integration signal.
- Read path uses `readl_poll_timeout()`, so hardware liveliness shows up quickly as timeout errors.
- Successful build requires both crypto RNG and platform-driver infrastructure, but hwrng support is conditional on matched data, not Kconfig here.

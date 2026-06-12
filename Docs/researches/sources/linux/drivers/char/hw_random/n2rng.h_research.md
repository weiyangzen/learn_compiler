# Research: sources/linux/drivers/char/hw_random/n2rng.h

## Purpose
Provides the Niagara2 RNG driver contract: control-register bit definitions for v1/v2 hardware, hypervisor fast-call IDs, device identity enums, and the shared `struct n2rng` layout used by `n2-drv.c`.

## Important APIs/Data Structures
- Register field constants for v1/v2 control words such as `RNG_v1_CTL_WAIT_SHIFT`, `RNG_v2_CTL_VCO_SHIFT`, and common enable bits `RNG_CTL_ES1..3`, `RNG_CTL_LFSR`.
- Hypervisor constants: `HV_FAST_RNG_*` and `HV_RNG_STATE_*`.
- Hypercall declarations: `sun4v_rng_ctl_read_v1/v2`, `sun4v_rng_ctl_write_v1/v2`, `sun4v_rng_data_read*`.
- `enum n2rng_compat_id`: distinguishes supported compatible strings and chip behavior.
- `struct n2rng_template`, `struct n2rng_unit`, `struct n2rng`: core driver data types, including self-test storage and retry thresholds.

## Control Flow
This header does not execute logic, but it shapes all control flow in `n2-drv.c`:
- Probe selects a `struct n2rng_template` from DT match data.
- Self-test and control programming choose v1/v2 field positions from these macros.
- Read and write loops interpret HV state, timeout, and buffer sizes from the defined constants.

## Dependencies
- Includes `struct platform_device`, `struct hwrng`, and delayed work types indirectly through kernel headers expected by the C file.
- Depends on assembly implementations or architecture support for the declared sun4v hypercalls.

## Integration Points
- Consumed directly by `n2-drv.c`.
- Connects platform match identity to chip-version-specific control encoding.
- Encapsulates the test-buffer and control-buffer memory layout used for physical-address hypervisor calls.

## Risks
- Bitfield constants must exactly match hypervisor expectations; a mismatch would silently program bad entropy-source behavior.
- `struct n2rng` embeds test and scratch buffers whose sizes are assumed by control/data paths; accidental layout changes would break physical-address hypercalls.
- The header exposes mutable `struct n2rng_template *data` semantics used as match data, so consumers must preserve object lifetime.

## Test/Build Signals
- Build-time success requires the declared hypercall symbols to exist for the target architecture.
- Constants like `SELFTEST_*`, retry limits, and `HV_RNG_NUM_CONTROL` are the main signals driving probe/self-test behavior in runtime logs from `n2-drv.c`.

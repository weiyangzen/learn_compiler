# Research: sources/linux/drivers/char/hw_random/n2-drv.c

## Purpose
Implements the Niagara2-family hardware RNG driver for SPARC sun4v systems. It bridges Linux `hwrng` callbacks to hypervisor-mediated RNG control and data operations, and it also owns the control-domain self-test and final configuration flow for supported chips (`n2`, `vf`, `kt`, `m4`, `m7`).

## Important APIs/Data Structures
- `struct n2rng`: per-device state including hypervisor API versioning, unit count, delayed work, test buffers, control words, and `struct hwrng`.
- `struct n2rng_unit`: stores four control-register images per entropy unit.
- `n2rng_generic_read_data()`, `n2rng_generic_write_control()`, `n2rng_generic_read_diag_data()`: retry wrappers around sun4v RNG hypercalls.
- `n2rng_data_read()`: `hwrng.data_read` callback that returns 32-bit chunks, buffering the upper half of a 64-bit hypervisor read.
- `n2rng_work()`: delayed worker that performs guest readiness checks or control-domain self-tests and final programming.

## Control Flow
- `n2rng_probe()` allocates `struct n2rng`, registers the highest supported HV RNG API version, discovers unit count from DT for multi-unit devices, initializes control ownership state, registers `hwrng`, and schedules immediate delayed work.
- Control domains run `n2rng_control_check()` then `n2rng_control_configure_units()` from `n2rng_work()`. Self-test mode uses diagnostic reads plus polynomial-based expected-value matching.
- Guest-only domains skip control programming and merely verify data reads via `n2rng_guest_check()`.
- `n2rng_data_read()` serves consumers only after `N2RNG_FLAG_READY`; failures clear readiness and reschedule testing.

## Dependencies
- Linux driver core: `platform_driver`, device tree matching, delayed work, `devm_hwrng_register()`.
- SPARC hypervisor interfaces from `asm/hypervisor.h` and declarations in `n2rng.h`.
- Device properties such as `rng-#units`.

## Integration Points
- Registers as platform driver `n2rng` for OF compatibles like `SUNW,n2-rng` and `ORCL,m7-rng`.
- Exposes entropy through the kernel hwrng framework.
- Relies on `n2rng.h` layout/constants and low-level sun4v hypercall entry points.

## Risks
- Readiness depends on successful delayed self-test; transient hypervisor or control-domain issues leave the RNG unavailable.
- Multi-unit support requires HV API v2; older hypervisors make such devices unusable.
- `n2rng_work()` uses a static retry counter shared across instances, which couples retry exhaustion across devices.
- Error recovery is coarse: failed reads drop readiness and re-enter self-test rather than isolating failing units.

## Test/Build Signals
- Builds as a normal platform driver module with OF table registration.
- Positive runtime signals are `Registered RNG HVAPI...`, `Selftest passed...`, and `RNG ready`.
- Negative signals include HV API registration failure, missing `rng-#units`, self-test dumps, and repeated `RNG error, retesting`.

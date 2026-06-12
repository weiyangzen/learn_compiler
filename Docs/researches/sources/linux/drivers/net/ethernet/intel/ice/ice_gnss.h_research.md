# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_gnss.h

## Purpose
`ice_gnss.h` defines constants, state, and conditional entry points for ICE GNSS support. It isolates GNSS-specific u-blox/I2C details and provides no-op stubs when the Linux GNSS subsystem is not enabled.

## Important APIs/Data Structures
- Constants identify the E810T GNSS I2C bus, polling delays, maximum tty write size, maximum I2C transfer sizes, and u-blox ZED-F9T register/address details.
- `struct gnss_serial` stores the PF back pointer, worker thread, and delayed read work item used by `ice_gnss.c`.
- Public APIs under `CONFIG_GNSS`: `ice_gnss_init()`, `ice_gnss_exit()`, and `ice_gnss_is_module_present()`.
- Stub APIs when GNSS is disabled return no effect or `false`.

## Control Flow
The header contains no runtime flow except conditional compilation. When `CONFIG_GNSS` is enabled, real functions are declared; otherwise callers compile against static inline stubs.

## Dependencies
- Uses ICE AdminQ I2C bit definitions such as `ICE_AQC_I2C_DATA_SIZE_M`.
- Depends on Linux kthread worker types for `struct gnss_serial`.
- Depends on `struct ice_pf` and `struct ice_hw` declarations supplied by including context.

## Integration Points
- Included by ICE probe/remove and feature-detection paths that initialize or tear down GNSS.
- Constants are consumed by `ice_gnss.c` to form AdminQ I2C transactions and schedule polling.
- The no-op stubs let core ICE code call GNSS hooks without scattering `#ifdef CONFIG_GNSS`.

## Risks
- Transfer-size constants encode hardware and u-blox protocol assumptions; mismatches can break command writes or data reads.
- Conditional stubs mean feature absence is silent at build time, so runtime tests must verify the relevant kernel config.

## Test/Build Signals
- With `CONFIG_GNSS=y/m`, the compiler must resolve real GNSS implementation symbols.
- Without `CONFIG_GNSS`, callers should still build and `ice_gnss_is_module_present()` should always be optimized to `false`.

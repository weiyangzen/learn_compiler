# Research: sources/linux/drivers/net/ethernet/ti/am65-cpts.h

## Purpose
- Defines the public interface for the TI K3 AM65 CPTS driver used by CPSW networking code.
- Provides real declarations when CPTS support is enabled and lightweight stubs when `CONFIG_TI_K3_AM65_CPTS` is disabled.

## Important APIs/Data Structures
- Forward-declares `struct am65_cpts`.
- `struct am65_cpts_estf_cfg` carries ESTF timer period and start time in nanoseconds.
- Main lifecycle APIs are `am65_cpts_create()` and `am65_cpts_release()`.
- Time and timestamp APIs are `am65_cpts_phc_index()`, `am65_cpts_ns_gettime()`, `am65_cpts_rx_timestamp()`, `am65_cpts_prep_tx_timestamp()`, and `am65_cpts_tx_timestamp()`.
- EST/taprio support uses `am65_cpts_estf_enable()` and `am65_cpts_estf_disable()`.
- Power-management hooks are `am65_cpts_suspend()` and `am65_cpts_resume()`.

## Control Flow
- Enabled builds expose functions implemented in `am65-cpts.c`.
- Disabled builds compile callers by returning an `ERR_PTR(-EOPNOTSUPP)` from create, `-1` from PHC index, zero time from `am65_cpts_ns_gettime()`, success from ESTF enable, and no-op behavior for timestamp and suspend/resume hooks.

## Dependencies
- Includes Linux device and OF declarations.
- Function prototypes reference `void __iomem`, `struct sk_buff`, and related kernel types that are expected to be available through normal kernel include context or caller includes.
- Controlled by `CONFIG_TI_K3_AM65_CPTS`.

## Integration Points
- Included by `am65-cpsw-nuss.c` for CPTS creation, datapath timestamping, hwtstamp support, and PM hooks.
- Included by `am65-cpsw-qos.c` for PHC time and ESTF timer control.
- Implemented by `am65-cpts.c`, which also exports the real symbols for modular users.

## Risks
- Stub return values are permissive for some APIs, especially ESTF enable returning success and timestamp functions silently doing nothing. Callers that require real timestamping must check configuration or creation status.
- The disabled stub for `am65_cpts_ns_gettime()` returns `s64` while the enabled declaration returns `u64`; this type mismatch is visible in the header and could trigger compiler diagnostics depending on configuration and prototypes.
- Consumers must not dereference `struct am65_cpts` internals; the type is opaque by design.

## Test/Build Signals
- Build signals include clean compilation with CPTS enabled and disabled.
- Runtime signals include hwtstamp operations returning `-EOPNOTSUPP` when CPTS is disabled and PHC/ESTF/timestamp behavior being available when CPTS is enabled and successfully created.

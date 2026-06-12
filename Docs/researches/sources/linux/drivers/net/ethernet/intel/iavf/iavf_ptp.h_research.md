# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_ptp.h

## Purpose
`iavf_ptp.h` is the public PTP interface for the IAVF driver. It exposes PTP lifecycle, capability, timestamp configuration, virtchnl command dispatch, and 32-bit timestamp extension functions to the rest of the driver while compiling to no-op stubs when kernel PTP support is disabled.

## Important APIs/Data Structures
The main declarations are `iavf_ptp_init()`, `iavf_ptp_release()`, `iavf_ptp_process_caps()`, `iavf_ptp_cap_supported()`, `iavf_virtchnl_send_ptp_cmd()`, `iavf_ptp_set_ts_config()`, and `iavf_ptp_extend_32b_timestamp()`. The header also defines `IAVF_PTP_40B_TSTAMP_VALID` as `BIT(24)`, used to test the descriptor field that marks a hardware timestamp as valid.

The header includes `iavf_types.h`, which defines `struct iavf_ptp` and `struct iavf_ptp_aq_cmd`. It references `struct iavf_adapter`, `struct kernel_hwtstamp_config`, and `struct netlink_ext_ack` through declarations used by the enabled and disabled interfaces.

## Control Flow
When `CONFIG_PTP_1588_CLOCK` is enabled, callers link to the full implementations in `iavf_ptp.c` and the virtchnl PTP command sender in `iavf_virtchnl.c`. When it is not enabled, all lifecycle and processing calls become empty inline stubs, capability checks return `false`, timestamp configuration returns `-1`, and timestamp extension returns `0`.

## Dependencies
The header depends on the kernel config symbol `CONFIG_PTP_1588_CLOCK`, bit macros such as `BIT()`, and IAVF PTP data definitions from `iavf_types.h`. It is consumed by data-path and virtchnl code that must compile both with and without PTP support.

## Integration Points
`iavf_ptp.c` provides most enabled implementations. `iavf_virtchnl.c` provides `iavf_virtchnl_send_ptp_cmd()` under the same config guard. `iavf_txrx.c` uses `IAVF_PTP_40B_TSTAMP_VALID` and `iavf_ptp_extend_32b_timestamp()` to populate Rx hardware timestamps. Adapter configuration and reset flows call the init/release/capability APIs through this header.

## Risks
The disabled stub for `iavf_ptp_set_ts_config()` returns `-1` instead of a named errno such as `-EOPNOTSUPP`, so callers should not depend on a precise disabled-build error. The disabled timestamp extension returning `0` is safe only if callers are gated by capability/config state. Any new PTP API added elsewhere must be guarded consistently or non-PTP builds will fail.

## Test/Build Signals
The most important signal is that the driver builds with both `CONFIG_PTP_1588_CLOCK=y/m` and disabled. Enabled builds should resolve the real functions, while disabled builds should compile all callers through the inline stubs without pulling in PTP clock symbols.

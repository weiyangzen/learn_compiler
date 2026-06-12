# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-qos.h

## Purpose
- Declares AM65 CPSW QoS state containers, MMIO register offsets/bitfields, and public QoS hooks used by the NUSS netdev driver.
- Provides no-op stubs when `CONFIG_TI_AM65_CPSW_QOS` is disabled.

## Important APIs/Data Structures
- `struct am65_cpsw_est` stores a selected EST command buffer and a variable-sized `tc_taprio_qopt_offload`.
- `struct am65_cpsw_mqprio` caches `tc_mqprio_qopt_offload`, total max rate, and shaper enable state.
- `struct am65_cpsw_iet` stores preemptible traffic classes, original maximum block configuration, and MAC Merge verify timeout.
- `struct am65_cpsw_ale_ratelimit` tracks flower policer cookies and packet rates for ALE broadcast/multicast rate limiting.
- `struct am65_cpsw_qos` combines EST, link speed/time, mqprio, IET, and ALE policer state per port.
- Public APIs are `am65_cpsw_qos_ndo_setup_tc()`, `am65_cpsw_qos_link_up()`, `am65_cpsw_qos_link_down()`, `am65_cpsw_qos_ndo_tx_p0_set_maxrate()`, `am65_cpsw_qos_tx_p0_rate_init()`, `am65_cpsw_iet_commit_preemptible_tcs()`, and `am65_cpsw_iet_common_enable()`.

## Control Flow
- Conditional compilation selects either real function declarations or inline stubs returning `-EOPNOTSUPP`/zero and doing nothing.
- The register macros define how implementation code programs common control, per-port control, IET control/status/verify, FIFO status, EST control, priority CIR/EIR shapers, and fetch command RAM.

## Dependencies
- Includes Linux netdevice definitions and packet scheduler types.
- Forward-declares `struct am65_cpsw_common` and `struct am65_cpsw_port` so users can include the header without full NUSS definitions first.
- Depends on kernel bit macros such as `BIT()`, `GENMASK()`, and time constants through included headers and normal kernel include context.

## Integration Points
- Embedded in `struct am65_cpsw_port` through `am65-cpsw-nuss.h`.
- Real declarations are implemented in `am65-cpsw-qos.c` and called from `am65-cpsw-nuss.c` netdev and phylink paths.
- Register definitions overlap with NUSS per-port/common register programming, so offsets must stay synchronized with hardware layout used by the core driver.

## Risks
- The header contains repeated definitions for several register offsets and fields, including common control, per-port control, FIFO status, EST control, and shaper offsets. Identical values avoid compile problems but increase maintenance risk.
- Stub behavior differs by API: disabled TX maxrate returns success while setup TC returns `-EOPNOTSUPP`; callers must treat disabled QoS consistently.
- `struct am65_cpsw_est` uses a flexible object allocation pattern through `struct_size()` in the C file; misuse as a fixed-size object would be unsafe.

## Test/Build Signals
- Build signals include clean compilation with QoS enabled and disabled, with users accepting inline stubs under disabled builds.
- Runtime signals include netdev open/link callbacks tolerating disabled QoS and traffic-control commands reaching real handlers when the config is enabled.

# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman.h

## Purpose
This header defines the shared FMan core interface used by DPAA port and MAC code. It exposes frame descriptor status bits, FMan resource types, interrupt/event identifiers, parser result layout, buffer-prefix settings, buffer-pool metadata, and the public `struct fman` service API.

## Important APIs/Data Structures
Key data structures are `struct fman`, `struct fman_dts_params`, `struct fman_port_init_params`, `struct fman_rev_info`, `struct fman_prs_result`, `struct fman_buffer_prefix_content`, `struct fman_ext_pools`, and `struct fman_buf_pool_depletion`. Important enums include `enum fman_port_type`, `enum fman_exceptions`, `enum fman_event_modules`, `enum fman_intr_type`, and `enum fman_inter_module_event`. Callback typedefs `fman_exceptions_cb` and `fman_bus_error_cb` define core exception and DMA bus-error handling.

## Control Flow
The header has no executable control flow, but it defines the call contract around FMan initialization and consumers. MAC/port users receive or bind a `struct fman`, register callbacks, pass port parameters, query revision/resource information, and update MAC frame constraints. Buffer-prefix and parse-result structures describe data that hardware places before packet payloads and that upper drivers parse after RX.

## Dependencies
The header includes Linux IO, interrupt, and OF IRQ headers, and relies on Linux types such as `u8`, `u16`, `u32`, `bool`, `irqreturn_t`, `struct device`, and `struct resource`. Its full `struct fman` embeds register-pointer types that are defined in `fman.c`, so the header acts as the cross-file ownership contract even though most register layouts are private to the C file.

## Integration Points
`fman.h` is included by `fman.c`, `fman_mac.h`, and downstream FMan port/MAC code. `fman_set_port_params()` is the main integration point from port initialization into the FMan core. `fman_register_intr()`/`fman_unregister_intr()` connect MAC-specific interrupt handlers to the central FMan IRQ demultiplexer. `fman_get_max_frm()` and `fman_get_rx_extra_headroom()` expose module-parameter policy to networking buffer setup code.

## Risks
This header exposes `struct fman` internals rather than keeping it opaque, which can couple consumers to core layout. Enum ordering is part of interrupt demultiplexing, so changes to `enum fman_inter_module_event` must stay aligned with FPM pending-bit mapping. Hardware-derived structures such as `struct fman_prs_result` must preserve byte layout and endian annotations.

## Test/Build Signals
Build signals include successful compilation of all FMan users after any signature, enum, or layout change. Runtime signals are indirect: MAC callbacks register under the expected events, ports receive valid QMan/channel and frame-size data, and packet paths correctly interpret parser results and buffer prefix fields.

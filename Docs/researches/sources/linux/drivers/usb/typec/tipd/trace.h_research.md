# Research: sources/linux/drivers/usb/typec/tipd/trace.h

## Purpose
This header declares the TIPD tracepoint interface for TPS6598x-family controllers. It converts raw interrupt, status, power-status, and data-status register values into symbolic ftrace output for generic TPS6598x, TPS25750, and Apple CD321x variants.

## Important APIs and Data Structures
The file defines `TRACE_SYSTEM tps6598x` and trace events for `tps6598x_irq`, `cd321x_irq`, `tps25750_irq`, `tps6598x_status`, `tps25750_status`, `tps6598x_power_status`, `tps25750_power_status`, `tps6598x_data_status`, and `cd321x_data_status`.

The important helper macros are symbolic printers such as `show_irq_flags()`, `show_cd321x_irq_flags()`, `show_tps25750_irq_flags()`, `show_status_conn_state()`, `show_status_pp_switch_state()`, `show_power_status_typec_status()`, `show_data_status_flags()`, and `show_cd321x_data_status_flags()`. These use masks from `tps6598x.h` to avoid printing composite bitfields as plain flags.

## Control Flow
There is no executable control flow beyond tracepoint evaluation. `core.c` calls the generated trace functions after reading hardware registers. The trace macros store raw fields in `TP_STRUCT__entry`, copy them in `TP_fast_assign`, and format them in `TP_printk`.

## Dependencies
The header includes `tps6598x.h`, `linux/stringify.h`, `linux/types.h`, and `linux/tracepoint.h`. It must be included by exactly one `trace.c` with `CREATE_TRACE_POINTS` and can be included by source files that call the generated trace functions.

## Integration Points
The variant hooks in `struct tipd_data` point at trace functions declared here, allowing `core.c` to use the right formatter for generic, TPS25750, or CD321x status layouts. The bottom `TRACE_INCLUDE_FILE` and `TRACE_INCLUDE_PATH` definitions integrate with `trace/define_trace.h`.

## Risks
Trace formatting depends on bit definitions staying synchronized with `tps6598x.h` and hardware variants. Mislabeling a reused bit can mislead debugging without affecting functional behavior. The macro `TPS_DATA_STATUS_TBT_CABLE_SPEED` and similar definitions are not used in the visible trace events, so adding cable-speed output would need careful verification.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_TRACING` and no trace macro redefinition errors. Runtime signals are clear ftrace output for plug events, power transitions, DP pin assignments, CD321x HPD/USB4 bits, and TPS25750 charger-detection states.

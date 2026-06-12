# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/trace.h

## Purpose
This header defines tracepoints for Tegra VDE register access and H.264 reference/IRAM setup. It gives developers visibility into low-level decode programming without adding ad hoc logging.

## Important APIs/data structures
The `register_access` event class is specialized as `vde_writel` and `vde_readl`. Additional events are `vde_setup_iram_entry`, `vde_ref_l0`, and `vde_ref_l1`. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation at this header.

## Control flow
The trace header is included by implementation files that call generated trace functions. Register helpers emit read/write events, while H.264 setup emits reference-list and IRAM entry events during decode context preparation.

## Dependencies
The header depends on Linux tracepoint infrastructure and `vde.h` for `struct tegra_vde` and `tegra_vde_reg_base_name`. One C file must define `CREATE_TRACE_POINTS` before including it to instantiate tracepoints.

## Integration points
`h264.c` uses the H.264-specific tracepoints; core register access helpers use the register events. The trace output labels register base regions using the helper in `vde.h`.

## Risks
Tracepoint field meanings must stay synchronized with IRAM table layout and register-base names. Since this is included in trace generation, include path changes can break build-time trace header resolution.

## Test/build signals
Build signal is successful tracepoint generation under the Tegra VDE module. Runtime signals include available `tegra_vde:*` trace events and meaningful output during decode when tracing is enabled.

# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.c

## Purpose
This file instantiates iwlwifi tracepoints and implements the RX tracing helper that splits RX packet tracing into a metadata/header event plus optional payload data event.

## Important APIs/Data Structures
The file defines `CREATE_TRACE_POINTS` before including `iwl-devtrace.h`, causing included trace headers to generate tracepoint definitions. It exports `iwlwifi_dev_ucode_event`, `iwlwifi_dev_ucode_cont_event`, and `iwlwifi_dev_ucode_wrap_event`. The implemented helper is `__trace_iwlwifi_dev_rx`.

## Control Flow
When sparse checking is not active, the file includes transport definitions, creates tracepoints, and exports selected tracepoint symbols. `__trace_iwlwifi_dev_rx` calls `iwl_rx_trace_len` to compute shortened RX trace length and header offset, emits `trace_iwlwifi_dev_rx`, and emits `trace_iwlwifi_dev_rx_data` only when the shortened trace length is smaller than the full packet length.

## Dependencies
It depends on Linux module support, iwlwifi transport state, tracepoint generation, and helper functions/macros from `iwl-devtrace.h`. A GCC diagnostic is disabled around tracepoint macro expansion when building with GCC.

## Integration Points
`maybe_trace_iwlwifi_dev_rx` in `iwl-devtrace.h` calls `__trace_iwlwifi_dev_rx` when RX tracepoints are enabled. Other modules can use exported firmware event tracepoints.

## Risks
Tracepoint generation is sensitive to include guards and `CREATE_TRACE_POINTS`; this file must be the single definition site. RX tracing trusts packet length and transport RX command metadata to compute offsets. Sparse builds intentionally avoid normal tracepoint macro expansion.

## Test/Build Signals
Build with and without `CONFIG_IWLWIFI_DEVICE_TRACING` and under sparse. Runtime checks should enable RX and RX-data tracepoints, verify non-data packets are fully traced, data MPDUs are shortened, and payload data is emitted only when needed.

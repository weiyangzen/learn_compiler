# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-debug.h

## Purpose
This header defines the iwlwifi logging and debug macro layer. It enforces newline-terminated format strings, declares backend logging helpers, defines debug domains, and maps semantic `IWL_DEBUG_*` macros to bitmask levels.

## Important APIs/Data Structures
The key enum is `enum iwl_err_mode` with regular, RFKILL, trace-only, and ratelimited modes. Backend declarations are `__iwl_err`, `__iwl_warn`, `__iwl_info`, `__iwl_crit`, and conditionally `__iwl_dbg`. `iwl_have_debug_level` checks `iwlwifi_mod_params.debug_level` when debug is compiled in.

Important macros include `IWL_ERR`, `IWL_ERR_LIMIT`, `IWL_WARN`, `IWL_INFO`, `IWL_CRIT`, `IWL_DEBUG`, `IWL_DEBUG_DEV`, `IWL_DEBUG_LIMIT`, `iwl_print_hex_error`, `iwl_print_hex_dump`, and domain-specific macros such as `IWL_DEBUG_FW`, `IWL_DEBUG_RADIO`, `IWL_DEBUG_RX`, and `IWL_DEBUG_EHT`.

## Control Flow
Most macro calls first compile-check that the format string ends in a newline, then call a backend with `(m)->dev` or an explicit `struct device`. Debug calls either compile to `__iwl_dbg` or to an empty inline depending on debug/tracing configuration. Hex dumps are printed only when debug support and matching level are enabled.

## Dependencies
It includes `iwl-modparams.h` for module debug levels and relies on kernel `BUILD_BUG_ON`, device types, printf attributes, and debug/tracing Kconfig symbols.

## Integration Points
This is the logging API used across iwlwifi source files. `iwl-debug.c` implements the backends, and `iwl-devtrace-msg.h` defines the corresponding message tracepoints.

## Risks
`CHECK_FOR_NEWLINE` assumes literal format strings with compile-time size; nonliteral or malformed use can break compilation. The macros assume objects passed as `m` contain a `dev` member. Adding new debug domains must avoid bit collisions and usually needs a semantic macro for readability.

## Test/Build Signals
Build with debug disabled and enabled to catch macro expansion differences. Tests or compile checks should cover newline enforcement, `IWL_DEBUG_*` no-op behavior without debug/tracing, debug-level filtering, and all domain bit masks fitting in `u32`.

# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/debug/interface/ia_css_debug.h

## Purpose
Declares CSS debug levels, logging macros, parameter dump flags, tracing helpers, and a broad set of debug dump/control APIs.

## Important APIs/Data Structures
Defines debug level constants, global `dbg_level`, `enum ia_css_debug_enable_param_dump`, macros such as `IA_CSS_ERROR`, `IA_CSS_ENTER`, and `IA_CSS_LEAVE`, inline `ia_css_debug_vdtrace()`, and APIs for dtrace level, binary/frame/pipe/stream dumps, SP sleep, FIFO/GAC state, debug mode DMA control, trace dump, PC dump, and hang status.

## Control Flow
Macros call `ia_css_debug_dtrace()` at fixed levels. `ia_css_debug_vdtrace()` gates output on `dbg_level >= level` and forwards to `sh_css_vprint()`.

## Dependencies
Includes CSS types, binary/frame/pipe/stream metadata, metadata config, internal CSS state, and Linux varargs/bits headers.

## Integration Points
Used across runtime and kernel encoders for tracing, parameter dumps, diagnostics, and hang investigation.

## Risks
Heavy debug output can affect timing. Some APIs are conditional on `SP_DEBUG`. Logging macros embed function and line data, so misuse in hot paths can flood logs.

## Test/Build Signals
Compile should cover SP debug and non-debug variants. Runtime signals include dtrace level filtering, parameter dump coverage, and debug-mode DMA enable/disable behavior.

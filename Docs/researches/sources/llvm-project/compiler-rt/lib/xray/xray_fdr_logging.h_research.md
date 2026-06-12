# Research: sources/llvm-project/compiler-rt/lib/xray/xray_fdr_logging.h

## Purpose

`xray_fdr_logging.h` declares the public internal entry points for the XRay FDR logging mode.

## Important APIs and Data Structures

The header declares `fdrLoggingInit()`, `fdrLoggingFinalize()`, `fdrLoggingHandleArg0()`, `fdrLoggingHandleArg1()`, `fdrLoggingFlush()`, and `fdrLoggingReset()`. It includes the XRay log interface and FDR record definitions.

## Control Flow

The declarations map to the `XRayLogImpl` lifecycle: initialize mode, handle instrumentation callbacks while active, finalize the mode, and flush captured buffers.

## Dependencies

It depends on `xray/xray_log_interface.h` for status types and `xray_fdr_log_records.h` for FDR mode context.

## Integration Points

`xray_fdr_logging.cpp` defines these functions and registers them under `"xray-fdr"`. `xray_log_interface.cpp` calls them through the selected `XRayLogImpl`.

## Risks

The header declares `fdrLoggingReset()` but the listed implementation file does not define it, so consumers must not assume it is part of the active registered mode unless provided elsewhere. Handler signatures must match the XRay interface exactly.

## Test and Build Signals

Signals include successful linkage of the registered FDR mode, handler installation through `__xray_set_handler*`, and compile checks that status return types match the public log interface.

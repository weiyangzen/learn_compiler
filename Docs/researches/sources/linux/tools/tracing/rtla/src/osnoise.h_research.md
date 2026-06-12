# Research: sources/linux/tools/tracing/rtla/src/osnoise.h

## Purpose
This header defines osnoise-specific parameters, mode selection, context management APIs, and exported tool operations for RTLA osnoise, hwnoise, and timerlat integration.

## Important APIs/Data Structures
`enum osnoise_mode` differentiates `MODE_OSNOISE` and `MODE_HWNOISE`. `struct osnoise_params` embeds `common_params` and adds runtime, period, threshold, and mode. It declares sentinel values `OSNOISE_OPTION_INIT_VAL` and `OSNOISE_TIME_INIT_VAL`, context APIs, configuration setters/restorers, `osnoise_apply_config()`, `osnoise_enable()`, command entry points, and external `tool_ops` objects.

## Control Flow
The header supports the flow where mode parsers allocate `struct osnoise_params`, `run_tool()` passes embedded `common_params` through callbacks, and implementation uses `to_osnoise_params()` to recover the container.

## Dependencies
It includes `common.h`, so it depends on all common RTLA declarations plus `container_of`. Runtime APIs require tracefs osnoise support.

## Integration Points
`osnoise_top.c` and `osnoise_hist.c` consume these declarations directly. `timerlat.c` uses some osnoise context setters for timerlat period and stop handling. `rtla.c` reaches osnoise through `osnoise_main()` and `hwnoise_main()`.

## Risks
The sentinel values are also invalid values; callers must distinguish unsupported/missing kernel files from a valid zero where zero is meaningful. `to_osnoise_params()` assumes `common` is the embedded member of the enclosing structure.

## Test/Build Signals
Compilation validates callback and parameter types across osnoise modes. Runtime validation comes from applying osnoise runtime/period/threshold and observing correct top/hist behavior.

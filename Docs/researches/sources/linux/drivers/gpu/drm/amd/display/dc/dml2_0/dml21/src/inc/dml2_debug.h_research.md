# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_debug.h

## Purpose

This header defines the DML2.1 debug, logging, and assertion macro layer. It provides compile-time log-level filtering and helper macros for scalar, array, and nested-array trace output.

## Important APIs/Data Structures

- `DML_ASSERT(condition)` maps to the platform `ASSERT`.
- `DML_LOG_FATAL`, `DML_LOG_ERROR`, `DML_LOG_WARN`, `DML_LOG_INFO`, `DML_LOG_DEBUG`, and `DML_LOG_VERBOSE` are the public logging macros.
- `DML_ASSERT_MSG()` logs context and then asserts when error logging is enabled.
- `DML_LOG_TOP_IF_ENTER/EXIT`, `DML_LOG_COMP_IF_ENTER/EXIT`, and `DML_LOG_FUNC_ENTER/EXIT` emit XML-like scope markers.
- `DML_LOG_DEBUG_*` scalar and array macros format booleans, integers, unsigned integers, and doubles.
- `DML_LOG_LEVEL_*` constants define fatal through verbose levels, with `DML_LOG_LEVEL_DEFAULT` set to warning.

## Control Flow

The header uses preprocessor conditionals around `DML_LOG_LEVEL` to either emit logging calls or compile them to `((void)0)`. Helper macros execute `do { ... } while (0)` blocks that call `DML_LOG_INTERNAL`, which maps to `dm_output_to_console`. Array macros use local loop variables inside macro bodies to print list-like output.

## Dependencies

It includes `os_types.h` and relies on `ASSERT` and `dm_output_to_console` from the surrounding display/kernel environment. It also uses `__func__` and `__LINE__` for contextual messages.

## Integration Points

DML2.1 implementation files include this header for assertions and optional tracing. `dml2_top_soc15.c` uses `DML_LOG_VERBOSE`, and PMO code uses `DML_ASSERT`. The log-level macro can be overridden before inclusion or by build flags to increase trace detail.

## Risks

Macros evaluate fields passed to them when the log level is enabled, so arguments should be side-effect free. The array macros declare loop variables inside macro bodies, which assumes a C dialect that permits declarations in `for` initializers. XML-like log output is not escaped. Disabled `DML_ASSERT_MSG` compiles to no-op at low log levels, so some diagnostics disappear unless log level is raised.

## Test/Build Signals

Builds at default and elevated `DML_LOG_LEVEL` values should compile cleanly. Useful tests include enabling debug/verbose logging to catch format issues, verifying that disabled levels produce no code-path side effects, and forcing an assertion path to confirm `DML_ASSERT_MSG` logs expected context.

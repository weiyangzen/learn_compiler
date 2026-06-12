# Research: sources/linux/include/linux/kmod.h

## Purpose
This header exposes the in-kernel module autoload request interface and fallbacks for kernels without module support.

## Important APIs/Data Structures
`__request_module(wait, name, ...)` is the core printf-style module request. `request_module()` waits for completion, `request_module_nowait()` does not, and `try_then_request_module(x, mod...)` evaluates an expression before requesting a module and retrying the expression.

## Control Flow
Consumers attempt an operation; if unavailable, they invoke `request_module()` or the `try_then_request_module()` wrapper to trigger userspace/module-loader resolution. Without `CONFIG_MODULES`, requests return `-ENOSYS` and the try wrapper only evaluates the original expression.

## Dependencies
The header depends on `CONFIG_MODULES`, errno values, and printf-format checking. Module loading implementation lives outside the header.

## Integration Points
It integrates subsystem lazy binding with module autoload aliases, userspace modprobe handling, and optional module support.

## Risks
Request strings are format-expanded and must not be attacker-controlled without validation. Synchronous requests can block. Retry macros may evaluate expressions more than once in module-enabled builds.

## Test/Build Signals
Tests should cover module-enabled and builtin-only builds, successful autoload, missing module errors, nowait behavior, and no unintended format-string expansion.

# Research: sources/linux/drivers/firmware/xilinx/zynqmp-debug.h

## Purpose
This header provides the small integration contract for the ZynqMP firmware debugfs API. It exposes real init/exit functions when debug support is enabled and no-op inline stubs otherwise.

## Important APIs and Data Structures
- `zynqmp_pm_api_debugfs_init()` initializes the debugfs directory and PM API file when `CONFIG_ZYNQMP_FIRMWARE_DEBUG` is reachable.
- `zynqmp_pm_api_debugfs_exit()` removes the debugfs tree when debug support is enabled.
- The include guard `__FIRMWARE_ZYNQMP_DEBUG_H__` prevents duplicate declarations.

## Control Flow
There is no standalone runtime flow in the header. Preprocessor selection with `IS_REACHABLE(CONFIG_ZYNQMP_FIRMWARE_DEBUG)` determines whether callers link to functions implemented in `zynqmp-debug.c` or compile empty inline functions.

## Dependencies
- `CONFIG_ZYNQMP_FIRMWARE_DEBUG` and the `IS_REACHABLE()` helper.
- The implementation side depends on debugfs and the ZynqMP firmware API, but callers of this header can remain unconditional because stubs are available.

## Integration Points
- The core ZynqMP firmware driver can call debugfs init/exit without wrapping every call site in preprocessor conditionals.
- The Makefile compiles `zynqmp-debug.o` only when the debug configuration is enabled, matching the non-stub branch in this header.

## Risks
- If the config guard diverges from the Makefile guard, callers could either miss real functions or reference symbols that are not linked.
- Because the no-op stubs silently discard calls, tests must ensure debugfs behavior is only expected when the config is actually enabled.

## Test/Build Signals
- With debug enabled, the declarations should resolve to symbols from `zynqmp-debug.o`.
- With debug disabled, callers should still build and no debugfs directory should be created.
- Configuration matrix builds should cover built-in and module-reachable combinations implied by `IS_REACHABLE()`.

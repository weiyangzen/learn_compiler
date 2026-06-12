# Research: sources/linux/include/linux/sys_info.h

## Purpose
This header defines kernel system-information dump masks and sysctl integration for requesting selected diagnostic information.

## Important APIs/Data Structures
It defines bit masks such as `SYS_INFO_TASKS`, `SYS_INFO_MEM`, `SYS_INFO_TIMERS`, `SYS_INFO_LOCKS`, `SYS_INFO_FTRACE`, `SYS_INFO_PANIC_CONSOLE_REPLAY`, `SYS_INFO_ALL_BT`, and `SYS_INFO_BLOCKED_TASKS`. APIs include `sys_info()`, `sys_info_parse_param()`, and, under `CONFIG_SYSCTL`, `sysctl_sys_info_handler()`.

## Control Flow
Callers parse a parameter string into a mask with `sys_info_parse_param()` or pass a mask directly to `sys_info()`. The sysctl handler connects proc/sys writes or reads to that diagnostic path when sysctl support is enabled.

## Dependencies
The header includes `linux/sysctl.h` for `struct ctl_table` and proc handler conventions.

## Integration Points
It integrates diagnostic dumping with sysctl and panic/debug flows. The panic console replay mask is called out as panic-specific because it needs special handling.

## Risks
Diagnostic masks may trigger expensive or sensitive dump paths such as task backtraces, lock state, or ftrace state. Panic-only behavior should not be reused for ordinary sysctl requests without validating implementation behavior.

## Test/Build Signals
Build signals include compilation with and without `CONFIG_SYSCTL`. Runtime signals include correct parsing of mask parameters, expected sysctl handler behavior, and safe output during panic or diagnostic requests.

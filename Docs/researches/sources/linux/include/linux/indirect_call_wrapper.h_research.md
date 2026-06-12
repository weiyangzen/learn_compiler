# Research: sources/linux/include/linux/indirect_call_wrapper.h

## Purpose
Provides macros that optimize common indirect calls into direct calls when retpoline or indirect-call mitigation is active.

## Important APIs/Data Structures
`INDIRECT_CALL_1()` through `INDIRECT_CALL_4()` compare a function pointer with known targets and call direct targets when matched. `INDIRECT_CALLABLE_DECLARE`, `INDIRECT_CALLABLE_SCOPE`, `EXPORT_INDIRECT_CALLABLE`, and `INDIRECT_CALL_INET*` handle declaration/export and IPv4/IPv6 specialization.

Representative macros/constants: `INDIRECT_CALL_1`, `INDIRECT_CALL_2`, `INDIRECT_CALL_3`, `INDIRECT_CALL_4`, `INDIRECT_CALLABLE_DECLARE`, `INDIRECT_CALLABLE_SCOPE`, `EXPORT_INDIRECT_CALLABLE`, `INDIRECT_CALL_INET`, `INDIRECT_CALL_INET_1`.

## Control Flow
Hot paths wrap indirect calls with a list of likely functions; enabled builds branch to direct calls, while disabled builds fall back to `f(__VA_ARGS__)`.

## Dependencies
- Configuration gates observed: `CONFIG_INET`, `CONFIG_IPV6`, `CONFIG_MITIGATION_RETPOLINE`.

## Integration Points
Used in networking and other hot paths sensitive to indirect-call mitigation overhead and `CONFIG_IPV6` availability.

## Risks
The candidate function signatures must match exactly. Listing targets in the wrong likelihood order can reduce performance, and configuration changes alter symbol visibility macros.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.

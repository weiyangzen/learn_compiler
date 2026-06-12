# Research: sources/linux/drivers/net/netdevsim/health.c

## Purpose
This file provides netdevsim devlink health reporter test coverage. It creates an empty reporter and a dummy reporter whose dump, diagnose, recover, and failure paths can be triggered from debugfs.

## Important APIs/Data Structures
The public API is `nsim_dev_health_init` and `nsim_dev_health_exit`. `struct nsim_dev_health` stores reporter pointers, debugfs directory, recovered message, binary payload length, and the `fail_recover` flag. `struct nsim_dev_dummy_reporter_ctx` carries a break message through `devlink_health_report`.

## Control Flow
Initialization creates the `empty` and `dummy` devlink health reporters, then creates `health/` debugfs files. Writing `break_health` copies a user message, strips a trailing newline, and reports it through the dummy reporter. The dummy dump emits the break message plus synthetic fmsg data; recover optionally records the break message unless `fail_recover` is set; diagnose reports the recovered message and the same synthetic data. Exit removes debugfs, frees the recovered message, and destroys reporters.

## Dependencies
The file depends on devlink health reporter APIs, devlink fmsg formatting helpers, debugfs, random bytes for binary fmsg payloads, dynamic memory allocation, and netlink extack messages.

## Integration Points
`nsim_dev` owns the `health` field and calls these functions during device lifecycle. Userspace can trigger reporter paths through debugfs and observe them through devlink health commands. The dummy reporter validates nested, array, scalar, string, and binary fmsg output support.

## Risks
`binary_len` is user-controlled through debugfs, so large allocations can intentionally fail. The fmsg sequence includes nested objects and arrays, making malformed nesting a regression risk. Recover stores only the last successful break message, and `fail_recover` is a one-path test knob that can hide normal recovery behavior.

## Test/Build Signals
Successful build requires devlink health support and debugfs. Runtime checks should create a netdevsim device, trigger `break_health`, verify dump/diagnose contents, toggle `fail_recover`, vary `binary_len`, and unload/remove the device without leaked reporter state.

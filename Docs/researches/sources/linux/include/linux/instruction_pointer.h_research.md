# Research: sources/linux/include/linux/instruction_pointer.h

## Purpose
Provides generic macros for obtaining the current and return instruction pointer in kernel code.

## Important APIs/Data Structures
`_RET_IP_` uses `__builtin_return_address(0)`, while `_THIS_IP_` uses a local label address unless an architecture overrides it.

Representative macros/constants: `_RET_IP_`, `_THIS_IP_`.

## Control Flow
Tracing, diagnostics, or low-level helpers expand these macros at the call site to capture code locations.

## Dependencies
- Direct includes: `asm/linkage.h`.

## Integration Points
Depends on architecture linkage support and can be overridden by arch headers.

## Risks
Return-address builtins have compiler and frame-layout caveats. Values are only meaningful for diagnostics/control flow that understands kernel text addresses.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.

# Research: sources/linux/tools/testing/shared/shared.h

## Purpose
Defines broad kernel-module compatibility macros and shared includes for userspace data-structure tests.

## Important APIs/Data Structures
Includes common Linux type/bug/kernel/bitops/gfp/RCU shims and defines `module_init`, `module_exit`, `MODULE_AUTHOR`, `MODULE_LICENSE`, `MODULE_DESCRIPTION`, and `dump_stack` placeholders.

## Control Flow
Kernel sources included in userspace tests include this header to satisfy module metadata, initialization, diagnostics, and base type dependencies.

## Dependencies
Depends on the shared `linux/*` compatibility headers.

## Integration Points
Base include for maple, xarray, VMA, and other userspace kernel-code test harnesses.

## Risks
Module init/exit and stack dumping are not real kernel behavior; tests relying on those side effects need explicit harness code.

## Test/Build Signals
Widespread successful shared test builds show this base shim is adequate.

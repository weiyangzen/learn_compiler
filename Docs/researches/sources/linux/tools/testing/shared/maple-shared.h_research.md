# Research: sources/linux/tools/testing/shared/maple-shared.h

## Purpose
Provides common configuration and compatibility definitions for userspace maple tree tests.

## Important APIs/Data Structures
Defines include guards, `CONFIG_DEBUG_MAPLE_TREE`, `CONFIG_MAPLE_SEARCH`, `MAPLE_32BIT`, RCU/freeing macros such as `rcu_cb` and `kfree_rcu`, and includes `shared.h` plus standard helpers.

## Control Flow
Maple tree shim and tests include this header before compiling kernel maple tree code, enabling debug/search paths and mapping kernel lifetime helpers to userspace equivalents.

## Dependencies
Depends on `shared.h`, standard library/time headers, and Linux init-style declarations.

## Integration Points
Central compatibility layer for `maple-shim.c` and VMA/maple test consumers.

## Risks
Debug config choices alter compiled maple tree behavior; lifetime macros are approximations of kernel RCU freeing.

## Test/Build Signals
Successful maple tree compilation and debug test behavior indicate the shared definitions are sufficient.

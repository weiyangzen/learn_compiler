# Research: sources/linux/tools/testing/shared/linux/rcupdate.h

## Purpose
Maps kernel RCU pointer helpers to userspace Userspace-RCU-compatible or simplified definitions.

## Important APIs/Data Structures
Defines `_RCUPDATE_H`, `rcu_dereference_raw`, `rcu_dereference_protected`, `rcu_dereference_check`, and `RCU_INIT_POINTER`, and includes `urcu.h`.

## Control Flow
Kernel code uses RCU pointer macros, which reduce to direct accesses or userspace-RCU primitives in the test build.

## Dependencies
Depends on the userspace RCU header `urcu.h` and local compiler/barrier assumptions.

## Integration Points
Enables maple tree, radix tree, xarray, and shared allocator code to compile with RCU annotations.

## Risks
Simplified dereference checks do not enforce kernel lockdep/RCU rules.

## Test/Build Signals
Tests that use RCU-protected structures compile and run under the shared harness.

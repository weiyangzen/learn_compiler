# Research: sources/linux/tools/testing/shared/linux/radix-tree.h

## Purpose
Adapts the kernel radix tree API for userspace shared tests.

## Important APIs/Data Structures
Defines `_TEST_RADIX_TREE_H`, `printv`, `call_rcu`, declares/defines `trace_call_rcu()`, and includes the real kernel radix tree header.

## Control Flow
Consumers compile radix tree code with logging and RCU callbacks redirected to userspace-compatible helpers.

## Dependencies
Depends on kernel radix tree headers, RCU shims, and shared logging support.

## Integration Points
Supports radix tree and xarray-related userspace tests.

## Risks
RCU callback behavior is simplified; timing-sensitive reclamation is not equivalent to the kernel.

## Test/Build Signals
Radix tree test build/run success validates the shim.

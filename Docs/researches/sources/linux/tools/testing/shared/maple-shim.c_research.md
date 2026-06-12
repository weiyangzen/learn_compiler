# Research: sources/linux/tools/testing/shared/maple-shim.c

## Purpose
Builds the kernel maple tree implementation inside the userspace test environment.

## Important APIs/Data Structures
Includes `maple-shared.h`, `linux/slab.h`, and `../../../lib/maple_tree.c`; defines `maple_rcu_cb()` for callback integration.

## Control Flow
The shim provides required compatibility definitions, then directly compiles the kernel maple tree source as part of the test binary.

## Dependencies
Depends on maple shared headers, slab allocator shims from `linux.c`, and the kernel `lib/maple_tree.c` source.

## Integration Points
Supplies maple tree implementation objects to userspace data-structure and VMA tests.

## Risks
Directly included kernel source can gain new dependencies that are not represented in userspace shims; RCU callbacks are simplified.

## Test/Build Signals
Build success and maple tree test execution validate the shim.

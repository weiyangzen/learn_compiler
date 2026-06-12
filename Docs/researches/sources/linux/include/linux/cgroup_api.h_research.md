# Research: sources/linux/include/linux/cgroup_api.h

## Purpose
Acts as a compatibility/include shim that simply includes `linux/cgroup.h`.

## Important APIs/Data Structures
This file defines no independent symbols. Its entire API surface is the transitive API from `cgroup.h`.

## Control Flow
No control flow is present. Inclusion redirects users to the full public cgroup API.

## Dependencies
Directly depends on `linux/cgroup.h` and therefore inherits its configuration guards, type definitions, and helper declarations.

## Integration Points
Existing code that includes `cgroup_api.h` receives the same public cgroup interfaces without changing include sites.

## Risks
Because it is only one include line, the risk is dependency masking: users may not realize they depend on the full cgroup public header. Any include-cycle issues come from `cgroup.h`, not this file.

## Test/Build Signals
Build validation is straightforward: compile a translation unit including `cgroup_api.h` under enabled and disabled cgroup configurations and ensure the expected `cgroup.h` APIs are visible.

# Research: sources/linux/include/linux/psi.h

## Purpose
Declares Pressure Stall Information APIs for tracking and exposing CPU, memory, I/O, and optional IRQ pressure.

## Important APIs/Data Structures
Exposes `psi_init()`, `psi_memstall_enter()`, `psi_memstall_leave()`, `psi_show()`, trigger create/destroy/poll helpers, and cgroup PSI helpers when cgroups are enabled.

## Control Flow
With `CONFIG_PSI`, scheduler and memory paths update PSI state and user-facing reads/polls use `psi_show()` and trigger helpers. With PSI disabled, many scheduler hooks compile into no-ops and resource count constants collapse through `psi_types.h`.

## Dependencies
Includes jump labels, PSI types, scheduler, poll, cgroup definitions, and kernfs-related trigger state through referenced types.

## Integration Points
Integrates scheduler accounting, memory stall annotations, proc/cgroup pressure files, and pollable threshold notifications.

## Risks
PSI accounting is hot-path scheduler state; overhead and locking must remain tightly controlled. Trigger thresholds and windows must be interpreted in nanoseconds and rate-limited correctly.

## Test/Build Signals
Build with `CONFIG_PSI`, cgroups, and IRQ time accounting combinations. Runtime checks include pressure file output and poll trigger wakeups under controlled CPU/memory/I/O stress.

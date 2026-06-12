# Research: sources/linux/include/linux/cpuhplock.h

## Purpose
This header declares CPU hotplug locking primitives and no-op fallbacks for builds without CPU hotplug. It provides read/write locking around CPU map and hotplug-sensitive operations.

## Important APIs/data structures
APIs include `cpus_write_lock()`, `cpus_write_unlock()`, `cpus_read_lock()`, `cpus_read_unlock()`, `cpus_read_trylock()`, lockdep assertions, hotplug disable/enable controls, CPU removal/device-down helpers, and `smp_shutdown_nonboot_cpus()`. `DEFINE_LOCK_GUARD_0(cpus_read_lock, ...)` supplies scoped cleanup support.

## Control flow
Writers block hotplug changes when updating CPU topology or masks. Readers protect code that needs stable CPU hotplug state. Disabled builds make locking APIs no-ops and return fixed values such as `-EPERM` for removal.

## Dependencies
It includes cleanup helpers and errno values, and forward-declares `struct device`.

## Integration points
It integrates CPU hotplug core, CPU device sysfs down paths, task mm CPU mask cleanup, SMP shutdown, and lockdep verification.

## Risks
Missing locks can race CPU online/offline and expose stale CPU masks or devices. Incorrect use of no-op stubs can hide bugs until hotplug-enabled builds. Scoped guards rely on compiler cleanup patterns and must not outlive the intended critical section.

## Test/build signals
Coverage requires hotplug-enabled and hotplug-disabled configurations. Runtime signals include lockdep assertions, CPU device down paths, CPU removal attempts, and shutdown of nonboot CPUs.

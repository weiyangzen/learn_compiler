# Research: sources/linux/include/linux/panic_notifier.h

## Purpose
Exposes the panic notifier chain and the `crash_kexec_post_notifiers` policy flag to components that need to run callbacks during panic handling.

## Important APIs/Data Structures
The header declares `panic_notifier_list` as an `atomic_notifier_head`, allowing notifier blocks to be registered elsewhere, and declares the boolean `crash_kexec_post_notifiers`.

## Control Flow
This header contains no inline logic. Control flow is defined by panic code invoking the atomic notifier chain and using `crash_kexec_post_notifiers` to decide ordering relative to crash-kexec.

## Dependencies
Includes `linux/notifier.h` and `linux/types.h` for notifier and boolean types.

## Integration Points
Subsystems that need panic-time notification include this header to access the global notifier list. Crash dump and kexec paths share the policy flag also declared in `panic.h`.

## Risks
Panic notifiers run in a highly constrained context. Registered callbacks must avoid blocking, unsafe locks, or dependencies on unstable system state. Duplicate declaration of the policy flag requires consistent definitions in core panic code.

## Test/Build Signals
Build signals are notifier users compiling against the atomic notifier type. Runtime signals include callback ordering during panic tests and correct interaction with crash-kexec notifier policy.

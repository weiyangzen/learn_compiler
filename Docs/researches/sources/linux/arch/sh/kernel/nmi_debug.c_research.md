# Research: sources/linux/arch/sh/kernel/nmi_debug.c

## Purpose
Optional NMI debugging aid that reacts to NMI-like die notifications and can dump diagnostic state.

## Important APIs/Data Structures
- Key functions: `nmi_debug_notify()`, `nmi_debug_setup()`

## Control Flow
The file parses the `nmi_debug` boot option, registers a die notifier when enabled, and uses nmi_debug_notify() as the callback for relevant debug events.

## Dependencies
- Included headers indicate dependencies on `linux/delay.h`, `linux/kdebug.h`, `linux/notifier.h`, `linux/sched.h`, `linux/sched/debug.h`, `linux/hardirq.h`.
- Legacy setup parsing is exposed through `nmi_debug` -> `nmi_debug_setup`.

## Integration Points
Built around the die-notifier chain and scheduler/debug helpers so SH can emit additional information during non-maskable or pseudo-NMI events.

## Risks
Debugging paths must avoid making a bad situation worse. Extra printing or state inspection in NMI context can introduce recursion or latency if used carelessly.

## Test/Build Signals
- Build signals are the __setup parser and notifier registration. Runtime signals are opt-in activation through the boot parameter and observable debug output when NMI-style events fire.

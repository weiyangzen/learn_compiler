# Research: sources/linux/drivers/s390/char/sclp_quiesce.c

## Purpose
Handles SCLP signal-quiesce events by initiating a controlled machine shutdown/halt path.

## Important APIs/Data Structures
Registers `sclp_quiesce_event` for `EVTYP_SIGQUIESCE`. The shutdown helper `do_machine_quiesce()` stops other CPUs and loads a wait PSW at address `0xfff`.

## Control Flow
Device init registers the SCLP event listener. When a quiesce event arrives, the handler redirects restart, halt, and power-off hooks to `do_machine_quiesce()` and invokes `ctrl_alt_del()`, causing the normal reboot path to use the quiesce PSW behavior.

## Dependencies
Depends on SCLP registration, SMP stop, reboot hooks, PSW loading, and control-alt-delete restart path.

## Integration Points
Connects firmware/operator quiesce events to Linux shutdown behavior.

## Risks
The handler changes global machine restart/halt/poweroff function pointers. Once invoked, shutdown behavior is intentionally terminal. Correct CPU stopping is required before loading the wait PSW.

## Test/Build Signals
Runtime signals are successful SCLP registration and system entering the expected wait state after an SCLP quiesce event.

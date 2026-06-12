# Research: sources/linux/drivers/leds/trigger/ledtrig-cpu.c

## Purpose
This trigger shows per-CPU activity and aggregate CPU activity on LEDs.

## Important APIs/Data Structures
`struct led_trigger_cpu` contains a per-CPU trigger pointer and active flag. `DEFINE_PER_CPU(struct led_trigger_cpu, cpu_trig)` stores per-CPU state, and `trig_cpu_all` represents aggregate CPU activity. `ledtrig_cpu(enum cpu_led_event ledevt)` is exported for CPU event callers.

## Control Flow
Init registers one trigger per possible CPU plus an aggregate trigger, registers syscore suspend/resume/shutdown handling, and installs CPU hotplug callbacks. `ledtrig_cpu()` receives CPU idle/start/stop/halt events, toggles the current CPU trigger, and updates the aggregate trigger based on active CPU count. Hotplug paths register and unregister per-CPU triggers as CPUs come and go.

## Dependencies
The file depends on LED trigger APIs, per-CPU variables, CPU hotplug state, atomic counters, syscore operations, and CPU LED event definitions.

## Integration Points
Architecture or scheduler idle paths can call `ledtrig_cpu()`. Users select trigger names like CPU-specific triggers or the aggregate CPU trigger through LED sysfs.

## Risks
The Kconfig disables this trigger on PREEMPT_RT, reflecting timing/locking constraints. Event accuracy depends on all relevant CPU paths calling `ledtrig_cpu()` consistently. Hotplug and syscore paths must avoid leaving LEDs stuck on during suspend or shutdown.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_CPU`. Runtime signals include registered CPU trigger names, LED activity during CPU load/idle transitions, and clean behavior across CPU hotplug and suspend/resume.

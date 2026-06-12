# Research: sources/linux/include/linux/sched/nohz.h

## Purpose
Declares scheduler interfaces for nohz/dynticks idle balancing, load accounting, and waking CPUs that have stopped periodic ticks.

## Important APIs/Data Structures
Exports or stubs `nohz_balance_enter_idle()`, `get_nohz_timer_target()`, `calc_load_nohz_start()`, `calc_load_nohz_remote()`, `calc_load_nohz_stop()`, and `wake_up_nohz_cpu()` depending on `CONFIG_NO_HZ_COMMON`.

## Control Flow
When a CPU enters nohz idle, scheduler code records it for idle balancing. Load accounting brackets nohz periods and can update remote runqueue load. Wake helpers poke nohz CPUs that need scheduler attention. Disabled configs compile most operations to no-ops.

## Dependencies
Depends on `CONFIG_NO_HZ_COMMON`, scheduler runqueue `struct rq`, timer tick/nohz implementation, and load average code.

## Integration Points
Connects scheduler balancing and load average accounting to tickless idle/full dynticks behavior.

## Risks
Missing wakeups to nohz CPUs can delay balancing or timer handling. Disabled stubs mean callers must tolerate no accounting changes when nohz is unavailable.

## Test/Build Signals
Build with nohz common on/off. Runtime signals include tickless idle balancing tests, load average under idle CPUs, and remote wake behavior.

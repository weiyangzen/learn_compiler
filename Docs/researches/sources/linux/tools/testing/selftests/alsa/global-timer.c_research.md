# Research: sources/linux/tools/testing/selftests/alsa/global-timer.c

## Purpose
Helper executable for the user-driven ALSA timer selftest; it binds to a global timer and counts asynchronous tick callbacks for a fixed timeout.

## Important APIs/Data Structures
Defines `async_callback()`, `bind_to_timer()`, global `ticked`, and `timer_name`. Uses `snd_timer_open()`, `snd_timer_params_*()`, `snd_async_add_timer_handler()`, `snd_timer_start()`, `snd_timer_stop()`, and `snd_timer_close()`.

## Control Flow
`main()` parses device, subdevice, and timeout arguments, sets line-buffered stdout, binds to the timer, prints a start marker, busy-waits until timeout despite SIGIO interruptions, then prints the total tick count.

## Dependencies
Depends on alsa-lib timer APIs and a timer device created by `utimer-test`.

## Integration Points
Launched by `utimer-test` through `popen()` as `./global-timer` and parsed by stdout markers.

## Risks
It busy-waits instead of sleeping, so it consumes CPU for the timeout. Error paths call `perror()` with some format-string-like messages and exit failure.

## Test/Build Signals
Builds as `TEST_GEN_PROGS_EXTENDED`. Runtime success is signaled by `Timer has started` followed by `Total ticks count: N`.

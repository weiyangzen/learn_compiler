# Research: sources/linux/include/linux/timerfd.h

## Purpose
Defines kernel-side timerfd flag groupings while including the timerfd UAPI.

## Important APIs/Data Structures
`TFD_SHARED_FCNTL_FLAGS` combines `TFD_CLOEXEC` and `TFD_NONBLOCK`. `TFD_CREATE_FLAGS` aliases the create-time allowed flags. `TFD_SETTIME_FLAGS` combines `TFD_TIMER_ABSTIME` and `TFD_TIMER_CANCEL_ON_SET`.

## Control Flow
Timerfd syscall implementations validate user-supplied flags against these masks before creating or arming timerfd objects.

## Dependencies
The header depends on `uapi/linux/timerfd.h` for the public flag values.

## Integration Points
`timerfd_create()` and `timerfd_settime()` syscall code use these masks to enforce ABI-valid flags.

## Risks
Changing masks changes accepted userspace ABI. Unknown flags should remain rejected by implementation code using these definitions.

## Test/Build Signals
Syscall tests should cover valid create/settime flags and rejection of unknown bits. Build signals are simple include and UAPI consistency checks.

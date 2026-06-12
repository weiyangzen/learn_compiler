# Research: sources/linux/net/netfilter/xt_LED.c

## Purpose
`xt_LED.c` implements the `LED` target, triggering LED subsystem events when packets match a rule.

## Important APIs/Data Structures
Kernel-only `struct xt_led_info_internal` stores a list node, refcount, trigger id, `struct led_trigger`, and timer. Userspace `struct xt_led_info` contains the trigger id, delay, always-blink flag, and hidden internal pointer.

## Control Flow
Checkentry validates the id string, reuses or creates a named LED trigger under a mutex, stores the internal pointer in target data, and increments the refcount. Runtime emits full-on, one-shot blink, or off events depending on delay and always-blink settings, and arms a timer for delayed off. Destroy decrements the refcount and, on last user, removes the trigger, shuts down the timer, unregisters the LED trigger, and frees memory.

## Dependencies
The file depends on x_tables, the Linux LED trigger subsystem, timers, mutex/list helpers, and skb metadata.

## Integration Points
It registers `LED` for IPv4 and optional IPv6. The `usersize` hides the kernel-only internal pointer from userspace.

## Risks
Trigger names are global inside the LED subsystem and can collide. Shared trigger timers mean rule deletion must not free state while another rule references it. Negative, zero, and positive delays have distinct semantics.

## Test/Build Signals
Build with LED trigger support. Test duplicate ids, invalid ids, positive/zero/negative delays, always-blink behavior, timer shutdown on deletion, and IPv4/IPv6 registration.

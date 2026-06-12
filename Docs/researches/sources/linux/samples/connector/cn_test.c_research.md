# Research: sources/linux/samples/connector/cn_test.c

## Purpose

Kernel connector sample that registers connector callbacks and periodically sends test messages to userspace over NETLINK_CONNECTOR.

## Important APIs and Data Structures

Uses `struct cb_id`, `struct cn_msg`, `cn_add_callback()`, `cn_del_callback()`, `cn_netlink_send()`, `timer_setup()`, `mod_timer()`, and module init/exit hooks.

## Control Flow

Init registers two connector ids by incrementing `cn_test_id.val`, starts a one-second timer, and logs the active id. The timer allocates a connector message, fills a counter payload, sends it, increments the counter, and rearms itself. Incoming connector messages are logged by `cn_test_callback()`. Exit deletes the timer and unregisters both ids.

## Dependencies

Depends on the connector subsystem, netlink skb metadata, timers, atomic allocation for timer context, jiffies/msecs conversion, and module parameter/logging infrastructure.

## Integration Points

Pairs with `samples/connector/ucon.c`, which subscribes to the connector group and can send traffic back to this module. It also serves as a module-level example for connector callback registration.

## Risks

Timer context requires `GFP_ATOMIC`; id mutation during init/exit must unregister the same two ids; the unused `nls` cleanup path is legacy-looking and should not be mistaken for the active connector socket owner.

## Test and Build Signals

Build with `CONFIG_SAMPLE_CONNECTOR`. Runtime validation is inserting the module, seeing periodic connector messages in `ucon`, sending `ucon -s` messages, and removing the module without timer or callback warnings.

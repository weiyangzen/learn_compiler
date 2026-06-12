# Research: sources/linux/drivers/regulator/event.c

## Purpose

`event.c` publishes regulator events over generic netlink. It packages a regulator name and event bitmask into a multicast message for userspace listeners.

## Important APIs and Data Structures

- `reg_event_seqnum` is an atomic sequence counter for generic netlink messages.
- `reg_event_mcgrps[]` defines the regulator multicast group.
- `reg_event_genl_family` defines the generic netlink family name, version, attributes, and multicast groups.
- `reg_generate_netlink_event()` allocates and sends one event message containing `struct reg_genl_event`.
- `reg_event_init()` registers the generic netlink family at `fs_initcall()` time.

## Control Flow

At init, the file registers the generic netlink family and logs a warning on failure. Event generation allocates an skb in atomic context, adds the generic netlink header with an incremented sequence number, reserves the event attribute, zeroes and fills the payload with regulator name and event mask, finalizes the message, and multicasts it.

## Dependencies

- Generic netlink and netlink attribute APIs.
- Regulator netlink UAPI definitions from `regulator/regulator.h` and private `regnl.h`.
- Atomic operations and module infrastructure.

## Integration Points

- Called by regulator framework code that wants to mirror regulator notifier events to userspace.
- Userspace subscribes to `REG_GENL_MCAST_GROUP_NAME` in the `REG_GENL_FAMILY_NAME` family.
- The payload carries `reg_name` and `event`, matching `struct reg_genl_event`.

## Risks

- `reg_generate_netlink_event()` uses `GFP_ATOMIC`; allocation failure drops events with `-ENOMEM`.
- Multicast return values can indicate no listeners or delivery errors and are returned directly to the caller.
- The family has no command handlers, only multicast output.
- Regulator names are truncated with `strscpy()` to the fixed payload field size.

## Test and Build Signals

- Build with generic netlink and regulator event UAPI headers.
- Init tests should verify family registration succeeds once.
- Runtime tests should subscribe from userspace, trigger regulator events, and verify sequence number, name, and event mask fields.
- Fault tests should cover skb allocation/header/attribute failures if using injection.

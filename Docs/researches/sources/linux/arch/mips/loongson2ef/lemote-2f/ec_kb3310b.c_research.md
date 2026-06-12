# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/ec_kb3310b.c

## Purpose
- Implements low-level register and command access to the KB3310B embedded controller used on YeeLoong-class machines.

## Important APIs/Data Structures
- `ec_read()` and `ec_write()` perform indexed register access through `EC_IO_PORT_HIGH/LOW/DATA` under `index_access_lock`.
- `ec_query_seq()`, `ec_query_event_num()`, and `ec_get_event_num()` drive SCI-style command exchange and event retrieval under `port_access_lock`.

## Control Flow
- Register accesses are serialized with spinlocks; command queries issue a command, poll the status port until the busy bit clears, and later poll the data-ready bit before reading the event byte.

## Dependencies
- Uses the port and register constants from `ec_kb3310b.h` and generic I/O helpers such as `inb()`, `outb()`, and `udelay()`.

## Integration Points
- Consumed by Lemote 2F suspend, reset, and likely laptop-specific drivers to read lid, battery, fan, and power events.

## Risks
- Timeout-driven polling and direct I/O port access are fragile under hardware variation; lock separation means callers must respect the expected command/read sequencing.

## Test/Build Signals
- Runtime validation comes from successful EC event reads, lid wakeups, and any EC-driven indicators like brightness or battery status.

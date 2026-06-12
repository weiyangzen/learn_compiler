# Research: sources/linux/include/linux/kmsg_dump.h

## Purpose
This header defines the kernel message dump interface used by crash/panic/oops consumers to retrieve printk records and persist them to storage or firmware logs.

## Important APIs/Data Structures
`enum kmsg_dump_reason` orders dump reasons from panic/oops/emergency through shutdown. `struct kmsg_dump_iter` tracks sequence ranges. `struct kmsg_dump_detail` carries reason and optional description. `struct kmsg_dumper` stores list linkage, dump callback, maximum reason filter, and registration state.
APIs include `kmsg_dump_desc()`, `kmsg_dump_get_line()`, `kmsg_dump_get_buffer()`, `kmsg_dump_rewind()`, `kmsg_dump_register()`, `kmsg_dump_unregister()`, and `kmsg_dump_reason_str()`, with disabled-printk stubs.

## Control Flow
A dumper registers itself, then panic/oops/shutdown paths invoke its callback with dump details. The callback initializes or rewinds an iterator and pulls lines or buffers from the printk ring. Unregistration removes the dumper from the global list.

## Dependencies
It depends on errno, list primitives, bool/size types, and `CONFIG_PRINTK`.

## Integration Points
It integrates printk storage with pstore, firmware crash logs, platform dumpers, and panic/oops handling.

## Risks
Callbacks may run during crash handling and must be robust with limited locking and failing hardware. Reason filtering depends on enum order. Disabled-printk stubs mean dumper code must handle no data gracefully.

## Test/Build Signals
Tests should cover registration/unregistration, line and buffer iteration, rewind behavior, reason filtering, panic/oops paths, and `CONFIG_PRINTK=n` compilation.

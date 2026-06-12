# Research: sources/linux/drivers/s390/net/ctcm_sysfs.c

## Purpose

`ctcm_sysfs.c` exposes CTCM CCW-group device attributes through sysfs. It lets users inspect or change the buffer size and protocol, inspect the channel type, and trigger statistics printing or reset for a grouped CTCM device.

## Important APIs and Data Structures

The file defines sysfs show/store handlers for `buffer`, `protocol`, `type`, and `stats`, then publishes them through `ctcm_attr_groups`. Handlers operate on `struct ctcm_priv`, its read/write `struct channel` pointers, and the associated netdev. `ctcm_print_statistics()` formats FSM state and transmit profile counters into a temporary buffer and logs them with `printk()`.

## Control Flow

`ctcm_buffer_show()` returns `priv->buffer_size`. `ctcm_buffer_write()` parses an unsigned integer, enforces the CTCM buffer limits and MTU constraints, updates both channels' `max_bufsize`, adjusts MTU if the device is not running, and marks both channels with `CHANNEL_FLAGS_BUFSIZE_CHANGED`.

`ctcm_proto_show()` returns the protocol. `ctcm_proto_store()` accepts only S390, Linux, MPC, or OS390 protocol values and updates `priv->protocol`. `stats_show()` requires the ccwgroup to be online, logs the current FSM/profile data, and returns `0`; `stats_write()` clears the write-channel profile data. `ctcm_type_show()` maps the first channel's driver-info type to a string.

## Dependencies

The file depends on Linux device/sysfs/slab APIs and `ctcm_main.h`. It uses CCW group state, netdev flags, local protocol and buffer constants, FSM state-string lookup, and CTCM debug macros.

## Integration Points

`ctcm_main.c` attaches `ctcm_attr_groups` through `ctcm_devtype`, making these attributes visible on CTCM group devices. Buffer changes are consumed later by `ctcm_checkalloc_buffer()` and `ctcm_ch_alloc_buffer()`. Protocol changes affect subsequent channel setup and netdev/MPC behavior when the group is brought online.

## Risks

Changing `protocol` while a device is already configured could desynchronize private state from already initialized channel/netdev behavior; the handler does not itself check group online state. Buffer writes only validate CTC header sizing, so MPC-specific header sizing is not separately enforced here. `stats_show()` logs statistics rather than returning the report through the sysfs read buffer, which is an unusual user-facing behavior.

## Test and Build Signals

Build signals are successful linkage of `ctcm_attr_groups`. Runtime signals include sysfs files appearing under CTCM group devices, valid buffer writes changing MTU before the device is running, invalid buffer/protocol writes returning `-EINVAL`, stats reset clearing profile counters, and type output matching the probed CCW device type.

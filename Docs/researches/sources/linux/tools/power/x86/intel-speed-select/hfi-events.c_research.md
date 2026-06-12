# Research: sources/linux/tools/power/x86/intel-speed-select/hfi-events.c

## Purpose

`hfi-events.c` listens for Linux thermal generic netlink Hardware Feedback Interface events and forwards CPU capability changes into the Intel Speed Select processing path. It subscribes to the thermal event multicast group, parses `THERMAL_GENL_EVENT_CPU_CAPABILITY_CHANGE` messages, extracts CPU, performance, and efficiency capability triples, and calls the existing Intel Speed Select level-change handler for the affected CPU.

This file provides the event-driven bridge between kernel HFI notifications and the userspace `intel-speed-select` logic.

## Important APIs and Data Structures

`struct hfi_event_data` stores the libnl socket handle and callback set used by the event listener. A single global instance named `drv` holds the active netlink state.

The callback helpers `ack_handler()`, `finish_handler()`, `error_handler()`, and `seq_check_handler()` implement standard libnl response handling. `send_and_recv_msgs()` sends a generic netlink request and waits until ACK, finish, or error handling updates the shared status integer.

`struct family_data` carries a requested multicast group name and resolved group id. `family_handler()` parses the `nlctrl` family response and scans `CTRL_ATTR_MCAST_GROUPS` for the requested group. `nl_get_multicast_id()` wraps this lookup for a named family and multicast group.

`struct perf_cap` holds one thermal capability triple: `cpu`, `perf`, and `eff`. `process_hfi_event()` maps `perf_cap->cpu` to an `isst_id` with `set_isst_id()` and then calls `process_level_change()`.

`handle_event()` is the main libnl valid-message callback. It parses thermal generic netlink attributes and handles only `THERMAL_GENL_EVENT_CPU_CAPABILITY_CHANGE`. Attribute payloads under `THERMAL_GENL_ATTR_CPU_CAPABILITY` are consumed as repeating triples in the order CPU, performance, efficiency.

`hfi_main()` is the entry point that checks CPU HFI support, allocates and connects the netlink socket, resolves the thermal multicast group, joins it, installs callbacks, and blocks in `nl_recvmsgs()` until an error or `hfi_exit()`. `hfi_exit()` sets the `_hfi_exit` flag to stop the receive loop.

## Control Flow

Startup enters `hfi_main()`. It calls `check_hf_suport()`, which uses `__cpuid(6, ...)` and checks bit 19 in `eax` to determine whether the CPU advertises HFI support. If unsupported, it prints an error and returns `-1`.

On supported systems, `hfi_main()` allocates a libnl socket, connects to generic netlink, allocates a default callback set, and stores both in global `drv`. It resolves the multicast id for `THERMAL_GENL_FAMILY_NAME` and `THERMAL_GENL_EVENT_GROUP_NAME` through `nl_get_multicast_id()`, then calls `nl_socket_add_membership()` to subscribe.

The event loop installs a custom sequence-check callback and sets `handle_event()` as the valid message callback. It then repeatedly calls `nl_recvmsgs(sock, cb)` while `_hfi_exit` is false and no libnl error has occurred.

For each valid thermal message, `handle_event()` parses attributes with `genlmsg_parse()`. On CPU capability change events, it iterates nested capability attributes, fills `perf_cap.cpu`, `perf_cap.perf`, and `perf_cap.eff` by index, and invokes `process_hfi_event()` whenever a full triple has been collected.

Shutdown is cooperative. Another part of the program calls `hfi_exit()`, which sets `_hfi_exit`; the next loop condition exits `hfi_main()`.

## Dependencies

The file depends on libnl generic netlink headers and libraries: `<netlink/genl/genl.h>`, `<netlink/genl/family.h>`, and `<netlink/genl/ctrl.h>`. Comments note development package names for Fedora/CentOS and Ubuntu.

It depends on Linux thermal generic netlink definitions from `<linux/thermal.h>`, including `THERMAL_GENL_FAMILY_NAME`, `THERMAL_GENL_EVENT_GROUP_NAME`, `THERMAL_GENL_EVENT_CPU_CAPABILITY_CHANGE`, `THERMAL_GENL_ATTR_MAX`, and `THERMAL_GENL_ATTR_CPU_CAPABILITY`.

It depends on local Intel Speed Select declarations from `"isst.h"`, including `debug_printf()`, `BIT()`, `__cpuid`, `struct isst_id`, `set_isst_id()`, and `process_level_change()`.

## Integration Points

Kernel integration occurs through the thermal generic netlink family and its event multicast group. The file does not poll sysfs; it reacts to asynchronous kernel notifications.

Intel Speed Select integration occurs through `set_isst_id()` and `process_level_change()`. The parsed performance and efficiency values are not directly used in this file; the event is treated as a trigger to refresh or process level state for the CPU.

Build integration is via the surrounding `intel-speed-select` target, which links against libnl and includes the generated local copy of `linux/thermal.h` prepared by the Makefile.

## Risks

`handle_event()` assumes the CPU capability attribute exists for capability-change events and iterates it without first checking `attrs[THERMAL_GENL_ATTR_CPU_CAPABILITY]` for `NULL`. A malformed or unexpected kernel message could cause a crash.

The nested capability parsing is positional. If the kernel changes the nested attribute structure or ordering, CPU, performance, and efficiency values may be assigned incorrectly. The parsed `perf` and `eff` fields are currently unused, so any future logic that relies on them should validate the thermal ABI shape carefully.

Resource cleanup is incomplete on the successful `hfi_main()` path: it returns `0` after the receive loop without freeing the socket or callback object. Error paths free the socket but comments state that the netlink library does not provide all desired deallocation calls; callback cleanup also appears limited.

`check_hf_suport()` contains a spelling mistake in the function name, which is harmless but can make symbol searches harder. The CPU feature check is x86-specific and depends on the local `__cpuid` macro/function.

## Test and Build Signals

Build validation is successful compilation and linking of the `intel-speed-select` utility with libnl development packages installed. Missing libnl headers or libraries will fail at compile or link time.

Runtime validation requires an HFI-capable Intel CPU and a kernel exposing thermal generic netlink CPU capability events. On unsupported CPUs, the expected signal is `CPU Doesn't support HFI` and a `-1` return from `hfi_main()`.

On supported systems, debug output should show initialization and received thermal event commands when `debug_printf()` is enabled. A capability-change event should cause `process_level_change()` to run for each CPU triple in the event payload. Cooperative shutdown can be validated by calling `hfi_exit()` and observing that the receive loop terminates.

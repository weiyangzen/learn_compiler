# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/netcons_basic.sh

## Purpose
This shell selftest verifies basic dynamic netconsole delivery over IPv4 and IPv6 in both basic and extended output formats.

## Important APIs/Data Structures
It sources `lib_netcons.sh`, uses `TARGET`, `OUTPUT_FILE`, `MSG`, `PORT`, `NAMESPACE`, and kselftest status variables from that library. Core helper calls include `check_for_dependencies`, `set_network`, `create_dynamic_target`, `set_user_data`, `listen_port_and_save_to`, `wait_for_port`, `validate_result`, `pkill_socat`, and `cleanup`.

## Control Flow
The script loads `netdevsim` and `netconsole`, sets printk levels, then loops over `FORMAT` values `basic` and `extended` and `IP_VERSION` values `ipv6` and `ipv4`. For each case it creates the network, configures a dynamic target, optionally sets userdata, starts a listener, writes a message to `/dev/kmsg`, waits for output, validates it, and cleans up.

## Dependencies
It depends on configfs dynamic netconsole support, namespaces, netdevsim, socat, printk access, and helpers from `lib_netcons.sh`.

## Integration Points
The test exercises the dynamic target configfs path and validates packet reception in a namespace through userspace capture.

## Risks
It writes to the kernel log buffer and changes `/proc/sys/kernel/printk`. Listener startup timing is handled by busywait but can still be environment-sensitive.

## Test/Build Signals
Signals are nonempty output file creation, successful format-specific validation, and final `ksft_pass`.

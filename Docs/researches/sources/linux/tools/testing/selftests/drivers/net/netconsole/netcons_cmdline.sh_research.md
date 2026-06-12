# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/netcons_cmdline.sh

## Purpose
This test verifies netconsole module command-line configuration, including parsing and initialization for interface-name and MAC-address bind modes.

## Important APIs/Data Structures
It sources `lib_netcons.sh` and uses `create_cmdline_str`, `set_network`, `listen_port_and_save_to`, `wait_local_port_listen`, `validate_msg`, and `do_cleanup`. `BINDMODE` selects `ifname` or `mac`.

## Control Flow
The script ensures netconsole can be managed as a module, unloads it, creates netdevsim networking, then loops over bind modes. For each mode it builds a `netconsole=` command string, loads the module with that parameter, listens for UDP output, writes to `/dev/kmsg`, waits for captured output, validates the message, kills socat, and unloads netconsole.

## Dependencies
It depends on modular netconsole, netdevsim, namespaces, socat, printk, and helper functions from `lib_netcons.sh`.

## Integration Points
Unlike dynamic configfs tests, this targets module-load command-line parsing and `init_netconsole()` flow.

## Risks
If netconsole is built in rather than modular, the module load/unload flow may skip or fail. The dependency check is present for the module but the generic dependency check is commented out.

## Test/Build Signals
Signals are successful module load with generated command line, message receipt, validation, and per-bind-mode pass output.

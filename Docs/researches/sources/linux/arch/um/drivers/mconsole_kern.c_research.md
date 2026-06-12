# Research: sources/linux/arch/um/drivers/mconsole_kern.c

## Purpose
Kernel half of UML's management console. It creates the Unix socket endpoint, parses and dispatches commands, exposes dynamic device config/remove operations, proxies kernel console output to mconsole clients, and emits boot/panic notifications.

## Important APIs/data structures
Important entry points include `mconsole_interrupt`, `mconsole_version`, `mconsole_proc`, `mconsole_config`, `mconsole_remove`, `mconsole_stop`, `mconsole_sysrq`, `mconsole_stack`, `mconsole_init`, `mconsole_notify_socket`, and `mconsole_register_dev`. Internal data structures include `mc_requests`, `mconsole_devices`, the `mem_mc` device, and the `clients` list for console streaming.

## Control flow
Socket readability triggers `mconsole_interrupt`, which repeatedly calls `mconsole_get_request`. Interrupt-safe commands run immediately; process-context commands are copied into `mc_requests` and drained by `mc_work_proc`. Device configuration and removal are delegated through registered `mc_device` callbacks, while stop/go handling temporarily blocks signals and services a restricted request loop on the same socket.

## Dependencies
Depends on `mconsole_user.c` for packet parsing/reply helpers, on `mconsole_kern.h` for device registration types, on `os.h` for socket creation, and on multiple drivers in this subset that register `mc_device` instances (`stdio_console.c`, `ssl.c`, `ubd_kern.c`, `vector_kern.c`, and the built-in `mem` device here).

## Integration points
This is the central operational bus for runtime reconfiguration of UML devices. It also integrates with reboot and panic notifiers and with `/proc/mconsole` notification output.

## Risks
The code mixes IRQ-context dispatch, process-context workqueue dispatch, list management, and socket lifetimes. The `mconsole_stop` loop is particularly sensitive because it changes fd blocking mode and reuses saved register state for sysrq.

## Test/build signals
Signals are socket creation under the UMID-derived path, successful `uml_mconsole` commands, correct runtime `config` or `remove` of supported devices, boot notification delivery, and optional `/proc/mconsole` user notifications.

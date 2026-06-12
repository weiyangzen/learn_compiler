# Research: sources/linux/arch/xtensa/platforms/iss/console.c

**Purpose**
Implements a simulator-backed serial/console device for the Xtensa ISS using `simcall` host I/O instead of real UART hardware.

**Important APIs/Data Structures**
- TTY operations `rs_open`, `rs_close`, `rs_write`, `rs_write_room`, `rs_proc_show`.
- Polling timer `rs_poll()`.
- Optional console hooks `iss_console_write()` and `iss_console_device()`.

**Control Flow**
The driver allocates a one-line `tty_driver`, starts a periodic timer on first open, polls simulator stdin with `simc_poll()`/`simc_read()`, pushes characters into the tty flip buffer, and writes outgoing data through `simc_write()`. If serial console support is enabled, a console initcall registers the same simulator-backed path for early printk output.

**Dependencies**
- Linux tty, console, timer, and seq_file frameworks.
- ISS `simcall` host I/O wrappers.

**Integration Points**
- Extends the ISS platform selected by `iss/Makefile` and uses the simulator syscalls defined in `platform/simcall*.h`.
- Provides both an interactive tty and optional kernel console.

**Risks**
- Polling-based input can lose responsiveness or waste cycles compared with interrupt-driven UARTs.
- Initialization ordering is explicitly delicate, which is why tty registration is deferred to `late_initcall()`.

**Test/Build Signals**
- Build signal: included only with `CONFIG_TTY`; console registration requires `CONFIG_SERIAL_CONSOLE`.
- Runtime signal: console/tty availability itself is the main proof of correctness.

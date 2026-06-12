# Research: sources/linux/arch/xtensa/platforms/iss/setup.c

**Purpose**
Provides simulator-specific platform setup for ISS, including command-line import from the host simulator and reboot/poweroff/panic handlers that terminate the simulation.

**Important APIs/Data Structures**
- `platform_setup(char **p_cmdline)`.
- Sys-off handlers `iss_power_off()` and `iss_restart()`.
- Panic notifier `iss_panic_event()`.

**Control Flow**
During platform setup the file asks the simulator for `argc`/`argv`, reconstructs a kernel command line if one was passed, registers a panic notifier that exits the simulator with a failure status, and installs restart/poweroff sys-off handlers. Restart falls back to `cpu_reset()`, while poweroff exits the simulator cleanly.

**Dependencies**
- Linux reboot/notifier/panic infrastructure and ISS `simcall` wrappers.

**Integration Points**
- Called from the generic Xtensa boot flow via `platform_setup()`.
- Works with `simcall.h` backends and the architecture `cpu_reset()` implementation.

**Risks**
- Command-line reconstruction assumes simulator-provided argv sizing is trustworthy.
- Panic/restart semantics are simulator-specific and bypass real hardware shutdown behavior.

**Test/Build Signals**
- Build signal: always built for the ISS platform.
- Runtime signal: ISS command-line import and simulator exit status are the visible effects.

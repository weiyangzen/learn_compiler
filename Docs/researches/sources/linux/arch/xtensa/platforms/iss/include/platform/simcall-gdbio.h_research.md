# Research: sources/linux/arch/xtensa/platforms/iss/include/platform/simcall-gdbio.h

**Purpose**
Defines the GDBIO-flavored simulator syscall numbers and inline trap wrapper used when ISS host I/O is provided through GDB breakpoints.

**Important APIs/Data Structures**
- Negative syscall constants such as `SYS_open`, `SYS_read`, and `SYS_write`.
- Inline `__simc(int a, int b, int c, int d)` using `break 1, 14`.
- Global `errno` storage for simulator-call results.

**Control Flow**
Callers load arguments into the Xtensa ABI registers expected by the GDBIO monitor, execute the breakpoint instruction, then read back the return value and `errno` from clobbered registers.

**Dependencies**
- Selected via `CONFIG_XTENSA_SIMCALL_GDBIO` from `simcall.h`.

**Integration Points**
- Provides the transport backend for the platform-agnostic wrappers in `platform/simcall.h`.

**Risks**
- Defines `errno` as a header-level static, so every translation unit gets its own copy; that is fine for immediate error checks but not a normal libc model.
- The ABI is monitor-specific and easy to break if register conventions change.

**Test/Build Signals**
- Build signal: only active when the GDBIO simcall backend is selected.
- Runtime signal: host-I/O failures are reflected through returned values and the local `errno` copy.

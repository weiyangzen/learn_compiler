# Research: sources/linux/arch/xtensa/platforms/iss/include/platform/simcall.h

**Purpose**
Presents a backend-agnostic inline API for host-side simulator operations such as file I/O, polling, exit, and argv retrieval.

**Important APIs/Data Structures**
- Wrappers `simc_exit`, `simc_open`, `simc_close`, `simc_ioctl`, `simc_read`, `simc_write`, `simc_poll`, `simc_lseek`, `simc_argc`, `simc_argv_size`, and `simc_argv`.
- Backend inclusion of either `simcall-iss.h` or `simcall-gdbio.h`.

**Control Flow**
This header chooses the concrete backend at compile time, then exposes small inline wrappers. Some wrappers guard unsupported simulator operations with `WARN_ONCE` fallbacks so callers receive a defined failure instead of missing symbols.

**Dependencies**
- Linux `WARN_ONCE` support and one of the backend simcall headers.

**Integration Points**
- Every ISS platform component uses this API rather than hardcoding one simulator trap mechanism.

**Risks**
- Capabilities depend on the selected backend; unsupported wrappers degrade to warnings and error returns, which platform code must tolerate.
- Pointer arguments are cast through `int`, so the interface is tightly bound to the Xtensa simulator ABI width.

**Test/Build Signals**
- Build signal: backend selection is controlled by `CONFIG_XTENSA_SIMCALL_*`.
- Runtime signal: unsupported calls emit `WARN_ONCE`; otherwise behavior is visible through ISS host-device operations.

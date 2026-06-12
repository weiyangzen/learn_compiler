# Research: sources/linux/arch/xtensa/platforms/iss/include/platform/simcall-iss.h

**Purpose**
Defines the native ISS simulator syscall numbers, selector constants, and inline `simcall` trap wrapper.

**Important APIs/Data Structures**
- ISS syscall numbers (`SYS_exit`, `SYS_open`, `SYS_select_one`, `SYS_iss_argc`, etc.).
- Selector constants `XTISS_SELECT_ONE_*`.
- Inline `__simc()` using the `simcall` instruction and a TU-local `errno`.

**Control Flow**
The wrapper places arguments in the simulator ABI registers, executes the `simcall` instruction, and interprets the modified registers as return value plus `errno`.

**Dependencies**
- Selected via `CONFIG_XTENSA_SIMCALL_ISS` from `simcall.h`.

**Integration Points**
- Backs ISS platform setup, console, networking, and simdisk code through the common wrappers in `simcall.h`.

**Risks**
- Like the GDBIO variant, this header keeps a per-translation-unit `errno`, which is adequate for immediate call-site checks but unconventional.
- The syscall-number table is simulator ABI, not Linux ABI; mismatches break host interaction wholesale.

**Test/Build Signals**
- Build signal: enabled when native ISS simcalls are configured.
- Runtime signal: all host-backed ISS device behavior depends on these wrappers succeeding.

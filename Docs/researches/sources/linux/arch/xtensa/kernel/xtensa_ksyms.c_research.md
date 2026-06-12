# Research: sources/linux/arch/xtensa/kernel/xtensa_ksyms.c

**Purpose**
Exports Xtensa-specific symbols needed by loadable modules, even when the implementation is only a stub.

**Important APIs/Data Structures**
- Stubbed atomic-like helpers `__sync_fetch_and_and_4()` and `__sync_fetch_and_or_4()`.
- `EXPORT_SYMBOL` declarations for both helpers.

**Control Flow**
Each helper immediately calls `BUG()`. The operational role of the file is symbol export, not real functionality.

**Dependencies**
- Module export infrastructure and Xtensa page-table headers.

**Integration Points**
- Lets modules resolve GCC builtins that expect these symbol names, but currently turns any real invocation into a kernel bug.

**Risks**
- The exported functions are traps, so a module relying on them will compile and load but crash at first use.
- Because the file looks like symbol plumbing, the runtime fatality can be surprising during porting.

**Test/Build Signals**
- Build signal: presence in the kernel image exposes the two exported symbols to modules.
- Runtime signal: any call site hits `BUG()` immediately; there are no mitigation paths or logs beyond the generic bug report.

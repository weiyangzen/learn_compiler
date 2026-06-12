# Research: sources/linux/arch/powerpc/include/asm/kgdb.h

## Purpose
Defines the PowerPC-specific KGDB register-buffer sizing and breakpoint encoding used by the generic kernel debugger. The header is small but architecture-critical because it tells KGDB how many bytes to exchange and which trap instruction to inject.

## Important APIs/Data Structures
`BREAK_INSTR` encodes the debugger trap instruction and `arch_kgdb_breakpoint()` emits it inline. `NUMREGBYTES`, `NUMCRITREGBYTES`, `DBG_MAX_REG_NUM`, and `BUFMAX` size the register save/restore protocol, with different layouts for `CONFIG_PPC64`, generic PPC32, and `CONFIG_PPC_E500`.

## Control Flow
There is almost no runtime control flow in the header itself. Compile-time configuration selects one of several register-layout branches, and callers either use the constants to size buffers or invoke `arch_kgdb_breakpoint()` to force an immediate trap into the debugger path.

## Dependencies
The file depends on kernel-only inclusion, architecture register numbering supplied elsewhere, and config symbols such as `CONFIG_PPC64` and `CONFIG_PPC_E500`. The inline assembly path assumes the toolchain accepts raw `.long` instruction emission.

## Integration Points
It plugs into generic KGDB code through shared constants and the architecture breakpoint helper. Any code that serializes PowerPC register state for remote debugging inherits the sizes and limits declared here.

## Risks
The main risk is ABI drift between these size constants and the real register save layout used by trap handling. The E500-specific `MAXREG` path is especially easy to break because it hand-encodes a sparse register set instead of deriving it from a single terminal index.

## Test/Build Signals
Build signals are mostly config coverage: this header is exercised when `CONFIG_KGDB` is enabled on PPC32, PPC64, and E500 variants. Useful validation is successful compilation plus a runtime breakpoint/register round-trip through KGDB on each register-layout branch.

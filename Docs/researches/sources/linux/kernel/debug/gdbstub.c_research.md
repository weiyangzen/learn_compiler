# Research: sources/linux/kernel/debug/gdbstub.c

## Purpose
This file implements the KGDB GDB remote serial protocol frontend. It receives and sends `$packet#checksum` frames, reads/writes registers and memory, manages thread selection and enumeration for GDB, handles breakpoint packets, and delegates architecture-specific continue/single-step exception handling.

## Important APIs and Data Structures
- `remcom_in_buffer` and `remcom_out_buffer` are the protocol input/output buffers.
- `gdb_regs` stores register data in GDB wire format.
- Packet helpers `get_packet()` and `put_packet()` implement framing, checksum, ACK/NAK, and reconnect handling.
- Conversion helpers include `kgdb_mem2hex()`, `kgdb_hex2mem()`, `kgdb_hex2long()`, and `kgdb_ebin2mem()`.
- Command handlers cover status, all-register get/set, memory read/write, individual register access, binary write, detach/kill, reboot, query, thread select/status, breakpoint set/remove, and exception pass.
- `gdb_serial_stub()` is the main command loop; `gdbstub_state()` bridges KDB-to-GDB state; `gdbstub_exit()` sends final exit status.

## Control Flow
`gdb_serial_stub()` initializes selected thread state, optionally reports the current exception to GDB, then loops over incoming packets. Recognized commands fill `remcom_out_buffer` directly or call helper handlers. Continue, single-step, detach, kill, and some architecture-handled commands leave the loop after `kgdb_arch_handle_exception()` returns a non-negative result.

Memory and register commands use nofault kernel copy helpers and architecture register accessors. Breakpoint packets select software breakpoints through debug-core helpers or hardware breakpoints through `arch_kgdb_ops`. Thread queries expose both normal task PIDs and per-CPU shadow threads for idle/stopped CPUs.

## Dependencies
The file depends on `debug_core.h`, KGDB architecture callbacks, `dbg_io_ops`, KDB poll functions when `CONFIG_KGDB_KDB` is enabled, kernel task iteration, PID namespace lookup, nofault memory access, cache flushing, reboot support, and architecture optional qXfer support.

## Integration Points
`debug_core.c` calls `gdb_serial_stub()` when KGDB is in GDB mode. KDB can feed packets through `gdbstub_state()` and execute GDB monitor commands via `qRcmd`. The kgdb console path uses `gdbstub_msg_write()` to forward kernel console text as GDB `O` packets.

## Risks
GDB memory-write packets can modify kernel memory, so lockdown checks in `debug_core.c` are important before entering this stub. Packet parsing relies on bounded buffers but still operates in a stopped-kernel context; malformed packets should return errors without blocking forever. Thread selection can only safely write registers for the current thread. Cache flushing after writes is architecture-dependent through `CACHE_FLUSH_IS_SAFE`.

## Test and Build Signals
Build coverage depends on `CONFIG_KGDB`, `CONFIG_KGDB_KDB`, `DBG_MAX_REG_NUM`, and architecture qXfer support. Runtime validation includes remote GDB attach, reading/writing registers, memory reads, safe memory writes, software and hardware breakpoints, thread enumeration, continue/single-step, detach, and optional KDB/GDB switching with `$3#33` or `qRcmd`.

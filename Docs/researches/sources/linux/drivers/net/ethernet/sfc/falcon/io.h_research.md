# Research: sources/linux/drivers/net/ethernet/sfc/falcon/io.h

## Purpose
This header provides low-level MMIO and SRAM access helpers for EF4 NICs. It encodes the Falcon BIU serialization rules for 128-bit CSRs and 64-bit SRAM while providing optimized unlocked paths for ordinary 32-bit registers and selected page-mapped doorbells.

## Important APIs/Data Structures
The main helpers are `_ef4_writeq()`, `_ef4_readq()`, `_ef4_writed()`, `_ef4_readd()`, `ef4_writeo()`, `ef4_reado()`, `ef4_writed()`, `ef4_readd()`, `ef4_sram_writeq()`, `ef4_sram_readq()`, `ef4_writeo_table()`, and `ef4_reado_table()`. Page helpers include `EF4_VI_PAGE_SIZE`, `EF4_PAGED_REG()`, `ef4_writeo_page()`, `ef4_writed_page()`, and `ef4_writed_page_locked()`.

The access value types are `ef4_oword_t`, `ef4_qword_t`, and `ef4_dword_t`, and the synchronization point is `ef4_nic::biu_lock`.

## Control Flow
Wide CSR and SRAM helpers log the access, acquire `biu_lock`, perform raw writes or reads in 64-bit chunks on 64-bit builds or 32-bit chunks otherwise, then release the lock. `ef4_writed()` and `ef4_readd()` perform single dword accesses without taking the BIU lock. Table helpers compute `reg + index * sizeof(ef4_oword_t)`. Page helpers derive per-VI offsets and use `BUILD_BUG_ON_ZERO()` constraints to limit the allowed special registers at compile time.

## Dependencies
The header depends on Linux `io.h`, spinlocks, `ef4_nic::membase`, `ef4_nic::biu_lock`, and logging macros through the surrounding driver. It also depends on architecture width through `BITS_PER_LONG` to choose qword I/O.

## Integration Points
Register programming in NIC, queue, event, filter, MAC, and PHY-support code goes through these helpers. `nic.c` uses read helpers for ethtool register dumps. Descriptor update paths use the page-mapped helpers for RX/TX descriptor update and event queue timer/read-pointer writes. The BIU lock protects multi-dword accesses shared across the whole NIC.

## Risks
The largest risk is interleaving multi-dword writes to unrelated CSRs or SRAM words, which the comments identify as causing lost writes. Using `ef4_writed()` on a register that actually needs wide locked access can violate BIU collector semantics. Conversely, taking the wrong page-helper route can trip hardware bugs around `TIMER_COMMAND[0]`. Raw MMIO accesses also depend on callers using the correct endian-aware EF4 value type.

## Test/Build Signals
Compile-time `BUILD_BUG_ON_ZERO()` expressions catch invalid page-helper register constants. Runtime validation comes from stable descriptor ring operation, interrupt/event delivery, ethtool register dumps, and absence of sporadic lost-write failures under concurrent queue and register activity. Lockdep or interrupt-context testing can expose misuse of `biu_lock`.

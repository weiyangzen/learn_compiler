# Research: sources/linux/drivers/net/ethernet/sfc/siena/io.h

## Purpose

`io.h` provides low-level MMIO and SRAM access helpers for the SFC Siena driver. Its main role is to hide Falcon-architecture bus-interface quirks around 128-bit CSRs, 64-bit SRAM, descriptor doorbells, page-mapped registers, and write serialization. The helpers are small inline functions used by hardware code such as `farch.c` to perform correctly ordered raw register reads and writes against `struct efx_nic` mappings.

## Important APIs and Data Structures

- `efx_reg()` adds `efx->reg_base` to a register offset.
- Raw helpers `_efx_writed()` and `_efx_readd()` perform 32-bit little-endian raw MMIO access. When `EFX_USE_QWORD_IO` is enabled, `_efx_writeq()` and `_efx_readq()` provide 64-bit access.
- Wide CSR helpers:
  - `efx_writeo()` writes a normal 128-bit CSR under `efx->biu_lock`.
  - `efx_reado()` reads a normal 128-bit CSR under `efx->biu_lock`.
  - `efx_writed()` and `efx_readd()` handle 32-bit CSR access, with writes intentionally unlocked for normal 32-bit or special high-dword doorbell writes.
- SRAM helpers:
  - `efx_sram_writeq()` and `efx_sram_readq()` access 64-bit SRAM words through a supplied mapping while holding `efx->biu_lock`.
- Table helpers:
  - `efx_writeo_table()` and `efx_reado_table()` index 128-bit table rows.
- Page-mapped helpers:
  - `efx_paged_reg()` computes a per-page/VI register address using `efx->vi_stride`.
  - `efx_writeo_page()` writes a full 128-bit page-mapped descriptor update register, guarded by compile-time allowed offsets.
  - `efx_writed_page()` writes page-mapped 32-bit registers or high dwords of descriptor update registers, also with compile-time allowed offsets.
  - `efx_writed_page_locked()` handles `TIMER_COMMAND`, locking page 0 because of a BIU collector invalidation bug.
- Architecture configuration macros:
  - `EFX_USE_QWORD_IO` is enabled on 64-bit builds.
  - `EFX_USE_PIO` is enabled only when x86-64 and write-combining `ioremap_wc` support are available.
  - `EFX_DEFAULT_VI_STRIDE` and `EF100_DEFAULT_VI_STRIDE` define common VI page spacing.

## Control Flow

For normal 128-bit CSR writes, callers pass an `efx_oword_t` to `efx_writeo()`. The helper logs a verbose trace, locks `efx->biu_lock`, writes either two 64-bit words or four 32-bit words depending on architecture support, then unlocks. Reads use the same lock and always assemble the four 32-bit words before logging.

For 64-bit SRAM access, `efx_sram_writeq()` and `efx_sram_readq()` derive a byte address from an index and the qword size, serialize through `biu_lock`, and use either native qword or two dword operations. These are used for buffer-table and SRAM-like table access where interleaved writes could be lost.

Fast-path descriptor notifications intentionally avoid the general 128-bit lock when using `efx_writed_page()` for the high dword of RX/TX descriptor update registers. The header comment explains that the hardware special-cases these write-only registers so a high-dword write commits the update safely with zeroed low bits.

The page-mapped macros wrap internal helpers with `BUILD_BUG_ON_ZERO()` checks. This creates compile-time enforcement that only known-safe page-mapped register offsets are written through each API.

## Dependencies

- Linux headers: `<linux/io.h>` for raw MMIO and `<linux/spinlock.h>` for `spin_lock_irqsave()`.
- Driver types and fields: `struct efx_nic` must provide `membase`, `reg_base`, `vi_stride`, `biu_lock`, and `net_dev`.
- Bitfield/value types such as `efx_oword_t`, `efx_qword_t`, and `efx_dword_t` come from local driver headers included by consumers.
- Register offsets in the compile-time guards are expected to match the constants in `farch_regs.h`.

## Integration Points

- `farch.c` uses these helpers for almost all Falcon/Siena hardware access: descriptor pointer tables, event queue tables, buffer-table SRAM, interrupt control, filter tables, RSS indirection, generated events, and flush commands.
- The locking policy in this header is part of the hardware contract for all consumers. Code that bypasses these helpers must independently satisfy the BIU collector and SRAM serialization rules.
- The page-mapped helpers are tied to queue/channel indexing because they combine register offsets with VI page numbers.

## Risks

- Misusing unlocked 32-bit writes for a normal 128-bit CSR can corrupt the BIU collector state or lose writes. The distinction between `efx_writeo()` and `efx_writed()` is hardware-significant.
- The page-mapped allowlists are intentionally narrow. Adding a register without understanding whether it is special-cased, 32-bit, or affected by the BIU bug could introduce subtle device failures.
- `EFX_USE_QWORD_IO` and `EFX_USE_PIO` are architecture-sensitive. Unusual write-combining or alignment behavior can affect PIO and MMIO correctness.
- Logging uses verbose netif tracing, but read/write side effects mean tracing alone cannot validate correctness.

## Test and Build Signals

- Compile-time guards in `efx_writeo_page()`, `efx_writed_page()`, and `efx_writed_page_locked()` are important build signals; invalid register use should fail compilation.
- Build coverage on 32-bit and 64-bit configurations exercises both dword and qword access paths.
- Runtime validation should focus on queue doorbells, event read-pointer updates, timer command writes on page 0, and repeated buffer-table/SRAM access under concurrent driver activity.
- Hardware tests are required for full confidence because the correctness constraints are tied to Falcon/Siena BIU behavior rather than pure C semantics.
